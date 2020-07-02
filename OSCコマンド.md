# Open Sound Controlからの制御
## 概要
Open Sound Controlで制御する際のコマンド一覧です。

OSC Bundle（複数のOSC Messeageを束ねたもの）ではなく単体のOSC Messeageとして送ってください。

## モータのID
コマンドをやり取りする際のモータIDは基板に印刷してある番号と一致しています。コマンドによっては全モータに一斉に同じ指令を送ることができるものがあり、その場合はIDに255を指定します。

ですので、コマンドの一部として送ることができるモータIDは 1-8, 255 のいずれかです。

## コマンドの種類

## コマンドを送信可能なタイミング
コマンドによっては送ることができるタイミングが限られているものがあります。各項目に「タイミング」として表示してあります。

| 表記 | 説明 |
| --- | ---|
| 常時 | いつでも送ることができるコマンドです。 |
| BUSY解除時 | BUSY状態ではないときに送ることができるコマンドです。 |
| モータ停止時 | モータが停止しているときに送ることができるコマンドです。 |
| HiZ状態 | ドライバ出力がHiZ状態になっているときに送ることができるコマンドです。 |

# 設定コマンド
## 基板全体の設定
### ```/setDestIp```
タイミング：常時

モータの状態に変化があったときに通知するメッセージや、問い合わせへ返答するメッセージなどの送り先IPアドレス(destIp)を指定します。このメッセージを送信したIPアドレスをdestIpに設定します。


また、destIpが設定されるまでは、STEP800からOSCメッセージの送信は行いませんので、一番最初にこのコマンドを送信してください。
```
返答: 
/destIp (int)destIp[0] (int)destIp[1] (int)destIp[2] (int)destIp[3] (bool)isNewDestIp
```
- destIp[0-3] : destIpの各桁
- isNewDestIp : destIpが変更されたかどうかを示します。変更されていると1, すでに同じアドレスが設定されていた場合は0です。

### ```/enableBusyReport (int)motorID (bool)enable```
タイミング：常時

指定したモータのBUSY状態に変化があったら自動で下記のメッセージを送信します。
```
/busy (int)motorID (bool)state
```
- motorID : モータのID (1-8)
- state : BUSYになった場合は1, BUSYでなくなった場合は0

### ```/enableHizReport (int)motorID (bool)enable```
タイミング：常時

指定したモータのHiZ（ハイインピーダンス）状態に変化があったら自動で下記のメッセージを送信します。
```
/busy (int)motorID (bool)state
```
- motorID : モータのID (1-8)
- state : HiZ状態になった場合は1, HiZ状態でなくなった場合は0

### ```/enableHomeSwReport (int)motorID (bool)enable```
タイミング：常時

指定したモータのHOMEスイッチ端子の状態に変化があったら自動で下記のメッセージを送信します。
```
/sw (int)motorID (bool)state
```
- motorID : モータのID (1-8)
- state : スイッチがクローズ（反応した）状態になったら1, オープンになったら0

### ```/enableMotorStatusReport (int)motorID (bool)enable```
タイミング：常時

指定したモータの動作状態(motorStatus)に変化があったら自動で下記のメッセージを送信します。
```
/busy (int)motorID (int)motorStatus
```
- motorID : モータのID (1-8)
- motorStatus : 0-3

| motorStatus | Motor status |
| --- | --- |
| 0 | モータ停止 |
| 1 | 加速中 |
| 2 | 減速中 |
| 3 | 一定速運転中 |

### ```/enableThermalStatusReport (int)motorID (bool)enable```
タイミング：常時

指定したモータの温度状態(thermalStatus)に変化があったら自動で下記のメッセージを送信します。
```
/busy (int)motorID (int)thermalStatus
```
- motorID : モータのID (1-8)
- thermalStatus : 0-3

| thermalStatus | Thermal status |
| --- | --- |
| 0,1 | thermal shutdown 状態 | 
| 2 | thermal warning 状態 | 
| 3 | 通常状態 | 

### ```/enableOverCurrentReport (int)motorID (bool)enable```
タイミング：常時

指定したモータが過電流状態(OCD, Over Current Detection)になったら自動で下記のメッセージを送信します。
```
/overCurrent (int)motorID
```
- motorID : モータのID (1-8)

過電流状態になった場合は、自動でHiZ状態になります。閾値は```/setOverCurrentThreshold```で設定できます。

### ```/enableStallReport (int)motorID (bool)enable```
タイミング：常時

指定したモータでストール（脱調）が検出された場合、自動で下記のメッセージを送信します。
```
/stall (int)motorID
```
- motorID : モータのID (1-8)

閾値は```/setStallThreshold```で設定できます。

## モータドライバの設定

### ```/configStepMode (int)motorID (int)stepMode```
タイミング：HiZ状態

マイクロステッピングのモードを切り替えます。
- motorID: 1-8
- stepMode: 0-7

| stepMode | Micro stepping mode |
| --- | --- |
| 0 | Full-step |
| 1 | Half-step |
| 2 | 1/4 microstep |
| 3 | 1/8 microstep |
| 4 | 1/16 microstep |
| 5 | 1/32 microstep |
| 6 | 1/64 microstep |
| 7 | 1/128 microstep |

初期状態では1/128マイクロステップモードになっています。

### ```/setSwMode (int)motorID (bool)swMode```
タイミング：HiZ状態

HOMEスイッチ端子に入力があった際に即時停止するかどうか(Switch mode)を指定します。
- motorID: 1-8
- swMode: 0-1

| swMode | Switch mode |
| --- | --- |
| 0 | HardStop interrupt （即時停止する）|
| 1 | User disposal （停止しない）|

初期状態では1のUser disposalになっています。

### ```/getSwMode (int)motorID```
タイミング：常時

上記のSwitch modeを取得します。
```
返答: 
/swMode (int)motorID (bool)swMode
```

### ```/getStatus (int)motorID```
- motorID: 1-8

タイミング：常時

モータドライバ(PowerSTEP01)のステータスを取得します。ステータスにはモータやアラーム、スイッチの状態などが含まれます。
```
返答:
/status (int)motorID (int)status
```
- status: 16bitのstatusレジスタ

### ```/setStallThreshold (int)motorID (int)threshold```
タイミング：常時

ストール検出の閾値を設定します。
- motorID: 1-8
- threshold: 0-127

閾値は下記のようになっていて、31.25mAから4Aまで、31.25mA刻みで設定します。
| threshold | Stall detection threshold |
| --- | --- |
| 0 | 32.25mA |
| 1 | 62.5mA |
| ... | ... |
| 126 | 3.969mA |
| 127 | 4000mA |

返答： ```/getStallThreshold```と同じです。
### ```/getStallThreshold```
タイミング：常時


### ```/setOverCurrentThreshold```
タイミング：常時


### ```/getOverCurrentThreshold```
タイミング：常時



## スピードプロファイル

### ```/setMaxSpeed (int)motorID (float)maxSpeed```
タイミング：常時

### ```/setAcc (int)motorID (float)acc```
タイミング：モータ停止時


### ```/setDec (int)motorID (float)dec```
タイミング：モータ停止時


### ```/setSpeedProfile (int)motorID (float)acc (float)dec (float)maxSpeed```
タイミング：モータ停止時


### ```/getSpeedProfile (int)motorID```
タイミング：常時
### ```/setFullstepSpeed (int)motorID (float)fullstepSpeed```
タイミング：HiZ状態

## KVAL
### ```/setKVAL (int)motorID (int)holdKVAL (int)runKVAL (int)accKVAL (int)setDecKVAL```
タイミング：常時

### ```/getKVAL (int)motorID```
タイミング：常時

### ```/setAccKVAL (int)motorID (int)accKVAL```
タイミング：常時

### ```/setDecKVAL (int)motorID (int)decKVAL```
タイミング：常時

### ```/setRunKVAL (int)motorID (int)runKVAL```
タイミング：常時

### ```/setHoldKVAL (int)motorID (int)holdKVAL```
タイミング：常時


## アラーム

# 原点復帰と座標
## home
## absolute position management

# モーション
## motion
## stop and free
## servo mode
### ```/```