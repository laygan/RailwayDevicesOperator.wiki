# BveTs Railway REAL-Devices Operator #

# このプログラムについて #
* BVE TrainsimのATSプラグインの一つ
* Rock On（みかんごーごー）氏により開発された DetailManager.dllと他のATSプラグインと連動して動作
* 目指せ鉄博シミュレーター

# 使い方 #
1. 車両ファイルのATSプラグインが格納されている場所を探します
vehicle.txtの「Ats = …\DetailManager.dll」がその場所です。
1. DetailManager.dllに読み込ませるプラグインファイルに「RailwayDevicesOperator.dll」を追加します
1. RailwayDevicesOperator.iniファイルに、制御用マイコンのシリアルCOMポート番号とATS端子台のデータを記載します。

# RailwayDevicesOperator.iniファイル #
RailwayDevicesOperator.dllが参照する設定ファイルです。セミコロンでコメントアウトされます。
```
[MC]
ComPort = 3

[AtsSx]
;Power = 
;Active = 
Bell = 0

[AtsP]
Power = 2
Pattern = 3
Break = 5
Release = 4
Active = 6
Fail = 7
;Bell = 

[Atc]
;Bell = 
```
## MCセクション ##
マイコン通信関連のパラメータ群です。
### ComPort ###
マイコンと通信するためのCOMポート番号を記載します。


## AtsSxセクション ##
ATS-Sx関連機器についてのパラメータ群です。
### Power ###
ATS-Sxの電源ランプのpanel番号を記載します。

### Active ###
ATS-Sxの動作ランプのpanel番号を記載します。

### Bell ###
ATS-Sxの警報ベルのsound番号を記載します。（デバック中）


## AtsPセクション ##
ATS-P関連機器についてのパラメータ群です。
### Power ###
ATS-Pの「P電源」ランプのpanel番号を記載します。

### Pattern ###
ATS-Pの「パターン接近」ランプのpanel番号を記載します。

### Break ###
ATS-Pの「ブレーキ動作」ランプのpanel番号を記載します。

### Release ###
ATS-Pの「ブレーキ開放」ランプのpanel番号を記載します。

### Active ###
ATS-Pの「ATS-P」ランプのpanel番号を記載します。

### Fail ###
ATS-Pの「故障」ランプのpanel番号を記載します。

### Bell ###
ATS-Pのチンベルのsound番号を記載します。


## Atcセクション ##
ATC関連機器のパラメータ群です。
### Bell ###
ATC現示ベルのsound番号を記載します。