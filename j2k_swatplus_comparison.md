# J2K（J2000）と SWAT+（SWATplus）の実装比較

## 概要

| 項目 | J2K / J2000 | SWAT+ |
|------|-------------|-------|
| 開発機関 | イエナ大学（Friedrich Schiller University Jena） | Texas A&M AgriLife Research |
| 実装言語 | **Java**（JAMSフレームワーク） | **Fortran 90** |
| アーキテクチャ | コンポーネント指向・モジュール結合型 | 手続き型・サブルーチン積み上げ型 |
| ファイル数 | 約80+ Javaクラス | 652+ Fortranファイル（`.f90`） |
| ライセンス | GNU LGPL v3 | 公開ソースコード |
| 対象スケール | HRU（流域全体まで対応） | HRU → サブ流域 → 流域 |
| 主な用途 | 水収支・流出解析（山地流域に強い） | 農業・土地利用・水質・収量解析 |

---

## 1. アーキテクチャと実装言語

### J2K

- **JAMS（Java-based Agricultural Modeling System）** フレームワーク上に構築
- 各水文プロセスを `JAMSComponent` を継承した独立した **Javaクラス** として実装
- `@JAMSVarDescription` アノテーションで変数の入出力を宣言的に定義
- コンポーネントをXMLで配線する疎結合設計 → プロセスの差し替え・追加が容易

```java
// J2K: SoilWaterBalance.java の例
@JAMSComponentDescription(title="SoilWaterBalance", author="Peter Krause", ...)
public class SoilWaterBalance extends JAMSComponent {

    @JAMSVarDescription(access = READ, description = "maximum MPS")
    public Attribute.Double maxMPS;

    public void run() { ... }
}
```

### SWAT+

- **Fortran 90** のサブルーチンとモジュールで構成
- `use` 文によってモジュールを読み込み、グローバル変数を共有
- `hru_control.f90` が全HRUプロセスを順次コールするトップダウン構造
- 652以上の `.f90` ファイルが機能ごとに分割されている

```fortran
! SWAT+: hru_control.f90 の例
subroutine hru_control
  use hru_module, only : hru, ihru, surfq, latq, sepbtm, ...
  call et_pot          ! 蒸発散ポテンシャル
  call et_act          ! 実蒸発散
  call surface         ! 表面流出
  call swr_percmain    ! 土壌水分経路
  call hru_hyds        ! ハイドログラフ集計
end subroutine
```

---

## 2. 積雪・融雪モデル

### J2K（`SnowModule.java`）

- **単純な気温指数法（Degree-Day法）**
- 蓄積温度（`tmin + tmean)/2`）がしきい値以下 → 降雪
- 融雪温度（`(tmax + tmean)/2`）がしきい値超 → 融雪
- 融雪量 = `ddf × (meltTemp - t_thres) × area`
- パラメータ：`ddf`（度日係数）、`t_thres`（温度しきい値）
- 積雪被覆面積の補正なし

### SWAT+（`sq_snom.f90`）

- **季節変動を考慮した気温指数法 + 積雪被覆曲線**
- 融雪係数が年間の日付によって正弦曲線で変動：
  ```fortran
  smfac = (meltmx + meltmn)/2 + sin((day - 81)/58.09) * (meltmx - meltmn)/2
  ```
- **積雪被覆率（snow cover depletion curve）** による補正：
  ```fortran
  snocov = rto_sno / (rto_sno + Exp(snocov1 - snocov2 * rto_sno))
  ```
- 雪のラグ温度（`timp`パラメータ）を使ったスノーパック温度の推定
- J2Kより物理的に詳細な表現

---

## 3. 蒸発散（ET）

### J2K

- 複数の PET 計算モジュールを選択可能（`J2K_base/src/potET/`）：
  - `PenmanMonteith.java`
  - `Penman.java` / `Penman1.java`
  - `HargreavesSamani.java`
  - `Haude.java`（ドイツで多用される経験式）
  - `RefET.java`
- 土壌水分による線形補正関数（`linETRed`）で実ETを算出
  ```java
  if (actMPS < linRed * maxMPS) {
      reduceET = actMPS / (linRed * maxMPS);
  }
  ```

### SWAT+（`et_pot.f90`、`et_act.f90`）

- 3手法を `bsn_cc%pet` で切り替え：
  - `case(0)`: **Priestley-Taylor法**
  - `case(1)`: **Penman-Monteith法**（デフォルト、植物トランスパイレーションも計算）
  - `case(2)`: **Hargreaves法**
  - `case(3)`: 観測値を直接読み込み
- Penman-Monteith では気孔コンダクタンス（`gsi`）、VPD応答、CO₂濃度補正を考慮
- 実ET：植物蒸散（`ep_day`）＋土壌蒸発（`es_day`）＋樹冠蒸発（`canev`）に分離

---

## 4. 表面流出

### J2K（`SoilWaterBalance.java`）

- **MPS（中間細孔貯留）を用いた概念的水収支モデル**
- 超過雨量は斜面勾配重み（`slope_weight`）で直接流出と地下水涵養に配分：
  ```java
  slope_weight = tan(slope * π/180) * latVertDist;
  dQ = slope_weight * inflow;
  gR = (1 - slope_weight) * inflow;
  ```
- 最大浸透量（`maxPerc`）によりキャップ
- CN法やGreen-Ampt法は使用しない → 物理的根拠は弱いが単純

### SWAT+（`sq_volq.f90`→`sq_daycn.f90` または `sq_greenampt.f90`）

- 2手法から選択：
  - **SCS曲線番号（CN）法**：土地利用・土壌・先行土壌水分条件に基づく経験式
  - **Green-Ampt浸透法**：亜日スケール（sub-daily）シミュレーション向け
- CN値は日々の土壌水分・傾斜・管理条件で動的に更新（`sq_dailycn`）
- ピーク流量：SCS三角形単位ハイドログラフ（`ero_pkq`）
- **土壌侵食（MUSLE法）** を表面流出と連動して計算

---

## 5. 土壌水分・側方流

### J2K（`SoilWaterBalance.java`）

- **単一層の概念モデル**
- 状態変数：`actMPS`（実中間細孔水）
- 側方流 ≒ 直接流出（`dirQ`）に統合されており明示的に分離しない
- `SoilWaterBalance_2.java` では超過貯留（`excStor`）を用いた遅延側方流を計算
- `SoilWaterBalanceWithTwoStorages.java` では MPS + LPS（大孔隙）の2層構造

### SWAT+（`swr_percmain.f90`、`rls_routesoil.f90`）

- **多層土壌モデル**（最大10層以上）
- 各層ごとに浸透量・側方流量を計算
- 側方流：キネマティックストレージモデル
- タイルドレーン（`qtile`）、地下水から土壌への毛管上昇（`gwsoilq`）も追跡
- **飽和超過流出（Saturation Excess Runoff）** を gwflow モジュールと連携して計算

---

## 6. 地下水モデル

### J2K

- `Groundwater.java`：**単一線形貯留（Linear Reservoir）**
  ```java
  outflow = (1.0 / k) * storage;
  ```
- `TwoCompGroundwater.java`：**2成分地下水モデル**（割れ目水 + 基質水）
  - 涵養量を `alpha` で分配し、それぞれ Nash Cascade で計算
  - パラメータ：`n1, k1`（成分1）、`n2, k2`（成分2）
- `CapillarRising.java`：地下水から土壌への毛管上昇

### SWAT+（`aquifer_module.f90`、`aqu_1d_control.f90`）

- **浅層帯水層**と**深層帯水層**の2層構造
- 浅層帯水層 → 基底流（baseflow）、深層帯水層 → 系外への損失
- `gwflow` モジュール（`gwflow_simulate.f90`）：オプションで**2次元地下水流動**を計算
  - `gwflow_lateral.f90`：横方向の地下水移動
  - `gwflow_channel_exch.f90`：河川との水交換
  - `gwflow_soil.f90`：不飽和帯との連結

---

## 7. 河道流出・ルーティング

### J2K（`NashCascade.java`、`ProcessRouting.java`）

- **Nash Cascade（線形貯留カスケード）** による概念的ルーティング
- `n` 個の線形貯留を直列配置し、各貯留から `1/k` の割合で流出：
  ```java
  outflow[i] = 1.0 / k * tanks[i];
  tanks[i] -= outflow[i];
  tanks[i+1] += outflow[i];
  ```
- 物理的な河道形状（断面、Manning係数）は使用しない
- `DRYvER` モジュール：季節的枯渇河川（Intermittent Stream）のモデル化

### SWAT+（`ch_rtday.f90`）

- **変動貯留係数法（Variable Storage Coefficient Method）**
  - Manning方程式により流速・断面積を計算
  - 河道満杯流量（bankfull）超過時は氾濫原フローをシミュレート
- 河道パラメータ：幅、深さ、Manning's n、勾配、透水係数（河床浸透損失）
- 河道蒸発損失も計算
- SD（Shallow Drainage）チャンネル（`sd_channel_control3.f90`）も別途モデル化

---

## 8. 空間補間（気象データの地域化）

### J2K（`Regionalisation_IDW.java`、`TemperatureLapseRate.java`）

- **IDW（逆距離加重法）** による観測点から HRU への気象補間
- 気温は **標準断熱減率（Lapse Rate）** で標高補正
  ```java
  outputValue = elevationdiff * (lapseRate / 100.0) + input;
  ```
- `RegionalisationForcedNIDW.java`：NIDW（正規化IDW）も選択可能
- `RainCorrectionRichter.java`：雨量計の系統誤差補正

### SWAT+（`cli_lapse.f90`、`hru_control.f90`）

- 観測所から HRU への対応は前処理で設定（`ob%wst`）
- オプションでラプスレート補正（`bsn_cc%lapse`）：
  ```fortran
  w%precip = w%precip + ob(iob)%plaps
  w%tmax   = w%tmax   + ob(iob)%tlaps
  ```
- 気象ジェネレーター（WGEN）による欠損データ補完

---

## 9. 水質・物質輸送

### J2K

- 基本的に**水量のみ**のモデル（Javaコアでは水質なし）
- 拡張モジュール `J2K_iso`：**安定同位体（δ¹⁸O, δD）** トレーサーによる流量分離
  - `IsotopeMixer.java`：2成分・3成分混合
  - `Isotope_fractionation.java`：同位体分別

### SWAT+

- **包括的な物質輸送モデル**：
  - 窒素（硝化・脱窒・有機態N・硝酸態N・アンモニア態N）
  - リン（有機態P・溶存P・堆積物付着P）
  - 農薬・殺虫剤（`pest_decay.f90`、`pest_lch.f90`）
  - 塩類（`salt_chem_hru.f90`、`cs_salt_module.f90`）
  - 重金属・その他構成物質（`cs_module`、User-defined CS）
  - 病原体（`pathogen_init`、`path_ls_process.f90`）
  - 安定同位体（`isotope_mixing.f90`、`isotope_fractionation.f90`）

---

## 10. 植生・農業管理

### J2K

- 土地利用別の ET 補正係数や LAI（葉面積指数）を**静的パラメータ**として設定
- 植生の動的成長モデルは基本モジュールに含まれない
- `J2K_Africa` 拡張：灌漑ダム管理（`IrrigationDam_*.java`）

### SWAT+（`pl_grow.f90`、`mgt_operatn.f90`）

- **動的植物成長モデル**（作物・草地・森林に対応）：
  - 積算熱量（PHU）に基づく成長・休眠・収穫サイクル
  - LAI・バイオマス・根深・収量を日単位で更新
- 農業管理操作（`mgt_operations_module.f90`）：
  - 施肥・農薬散布・耕起・灌漑・放牧・収穫などを日程表で設定
- **BMP（Best Management Practice）** 評価：フィルターストリップ、草路、人工湿地

---

## 11. 侵食・堆積物輸送

### J2K

- 堆積物輸送の計算は基本モジュールに**含まれない**
- 一部の拡張版で実装

### SWAT+（`ero_eiusle.f90`、`ero_ysed.f90`）

- **MUSLE（修正普遍土壌流亡公式）** による HRU の侵食量計算
  - ピーク流量・表面流出量・USLE の各因子（K, C, P, LS）を使用
- 河道内堆積物輸送（`sd_channel_sediment3.f90`）：
  - 粒径分布（砂・シルト・粘土・細小凝集体・粗大凝集体）ごとに追跡

---

## 12. 都市水文・構造物

### J2K

- 都市流出の専用モジュールは限定的
- `J2K_Africa` では貯水池・ダム（`Dam_*.java`）の水収支を管理：
  - 流入・放流・蒸発・ポンプ輸送を個別クラスで実装

### SWAT+

- 都市 HRU モデル（`hru_urban.f90`、`hru_urbanhr.f90`）：日・時間ステップ対応
- 貯水池・ウェット/ドライポンドの水収支（`reservoir_module.f90`）
- パディ（水田）シミュレーション（`wetland_control`、パディ灌漑）
- 浄化槽（Septic system）の土壌内処理（`sep_biozone.f90`）

---

## 13. 時間ステップと精度

| 項目 | J2K | SWAT+ |
|------|-----|-------|
| 基本時間ステップ | 日（一部時間対応） | 日（`time%step=1`）または時間未満（subdaily） |
| 地下水時間スケール | 線形貯留で遅延 | 浅層・深層分離、日単位遅延 |
| 河道ルーティング | Nash Cascade（概念的） | 変動貯留係数法（Manning方程式） |

---

## 14. キャリブレーション

### J2K（`J2K_base/src/efficiencies/`）

- `NashSutcliffe.java`：NSE（Nash-Sutcliffe効率）
- `IndexOfAgreement.java`：一致指数
- `VolumeError.java`：体積誤差
- パラメータ調整はモデル外部で実施

### SWAT+（`calsoft_*.f90`、`calhard_control.f90`）

- **ソフトキャリブレーション**（`calsoft_hyd.f90`）：
  - 流量成分（ET、浸透、側方流）ごとの目標値を設定し、パラメータを自動調整
- **ハードキャリブレーション**（`calhard_control.f90`）：
  - 観測流量に対してパラメータを最適化
- `cal_parm_read.f90` + `chg_par.f90`：パラメータ変更スクリプト対応

---

## まとめ：モデル選択の指針

| 用途 | 推奨 |
|------|------|
| 山地流域の水収支・洪水解析 | **J2K**（物理概念が明確、実装が透明） |
| 農業流域の水質・作物収量解析 | **SWAT+**（農業管理・物質輸送が充実） |
| 安定同位体を用いた流量分離 | **J2K**（J2K_iso）または **SWAT+**（isotope_mixing） |
| 都市流域・BMP評価 | **SWAT+** |
| モデルコンポーネントの差し替え | **J2K**（JAMSフレームワーク） |
| 大規模流域の多物質輸送 | **SWAT+** |
| データ要求量を抑えたい場合 | **J2K**（パラメータが少ない） |

---

## 参考：主要ソースファイル対応表

| プロセス | J2K ファイル | SWAT+ ファイル |
|----------|-------------|----------------|
| 積雪・融雪 | `SnowModule.java` | `sq_snom.f90` |
| 土壌水分収支 | `SoilWaterBalance.java` | `swr_percmain.f90` |
| 蒸発散（PET） | `PenmanMonteith.java` 他 | `et_pot.f90` |
| 地下水 | `Groundwater.java`, `TwoCompGroundwater.java` | `aquifer_module.f90`, `gwflow_simulate.f90` |
| 表面流出 | `SoilWaterBalance.java`（MPS超過） | `sq_volq.f90`（CN法/Green-Ampt） |
| 河道ルーティング | `NashCascade.java` | `ch_rtday.f90` |
| 空間補間 | `Regionalisation_IDW.java` | `cli_lapse.f90` |
| 植物成長 | （静的パラメータ） | `pl_grow.f90` |
| 侵食 | （基本なし） | `ero_eiusle.f90`, `ero_ysed.f90` |
| 同位体 | `IsotopeMixer.java` 他 | `isotope_mixing.f90` |
| HRU制御 | `SoilWaterBalance.run()` | `hru_control.f90` |
