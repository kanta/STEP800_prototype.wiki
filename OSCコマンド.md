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

# 基板全体の設定
## ```/setDestIp```
タイミング：常時

モータの状態に変化があったときに通知するメッセージや、問い合わせへ返答するメッセージなどの送り先IPアドレス(destIp)を指定します。このメッセージを送信したIPアドレスをdestIpに設定します。


また、destIpが設定されるまでは、STEP800からOSCメッセージの送信は行いませんので、一番最初にこのコマンドを送信してください。
```
返答: 
/destIp (int)destIp[0] (int)destIp[1] (int)destIp[2] (int)destIp[3] (bool)isNewDestIp
```
- destIp[0-3] : destIpの各桁
- isNewDestIp : destIpが変更されたかどうかを示します。変更されていると1, すでに同じアドレスが設定されていた場合は0です。

## ```/enableBusyReport (int)motorID (bool)enable```
タイミング：常時

指定したモータのBUSY状態に変化があったら自動で下記のメッセージを送信します。
```
/busy (int)motorID (bool)state
```
- motorID : モータのID (1-8)
- state : BUSYになった場合は1, BUSYでなくなった場合は0

## ```/enableHizReport (int)motorID (bool)enable```
タイミング：常時

指定したモータのHiZ（ハイインピーダンス）状態に変化があったら自動で下記のメッセージを送信します。
```
/HiZ (int)motorID (bool)state
```
- motorID : モータのID (1-8)
- state : HiZ状態になった場合は1, HiZ状態でなくなった場合は0

## ```/enableHomeSwReport (int)motorID (bool)enable```
タイミング：常時

指定したモータのHOMEスイッチ端子の状態に変化があったら自動で下記のメッセージを送信します。
```
/homeSw (int)motorID (bool)state
```
- motorID : モータのID (1-8)
- state : スイッチがクローズ（反応した）状態になったら1, オープンになったら0

## ```/enableMotorStatusReport (int)motorID (bool)enable```
タイミング：常時

指定したモータの動作状態(motorStatus)に変化があったら自動で下記のメッセージを送信します。
```
/motorStatus (int)motorID (int)motorStatus
```
- motorID : モータのID (1-8)
- motorStatus : 0-3

| motorStatus | Motor status |
| --- | --- |
| 0 | モータ停止 |
| 1 | 加速中 |
| 2 | 減速中 |
| 3 | 一定速運転中 |

# モータドライバの設定
## ```/setMicrostepMode (int)motorID (int)STEP_SEL```
- motorID: 1-8, 255
- STEP_SEL: 0-7

タイミング：HiZ状態

マイクロステッピングのモードを切り替えます。
| STEP_SEL | Micro stepping mode |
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

## ```/getMicrostepMode (int)motorID```
- motorID: 1-8, 255

タイミング：常時

マイクロステッピングのモードを取得します。STEP_SELについては```/setMicrostepMode```の項目を参照してください。
```
返答: 
/microstepMode (int)motorID (int)STEP_SEL
```

## ```/setSwMode (int)motorID (bool)SW_MODE```
- motorID: 1-8, 255
- SW_MODE: 0-1

タイミング：HiZ状態

HOMEスイッチ端子に入力があった際に即時停止するかどうか(Switch mode)を指定します。
| SW_MODE | Switch mode |
| --- | --- |
| 0 | HardStop interrupt （即時停止する）|
| 1 | User disposal （停止しない）|

初期状態では1のUser disposalになっています。

## ```/getSwMode (int)motorID```
タイミング：常時

上記のSwitch modeを取得します。
```
返答: 
/swMode (int)motorID (bool)swMode
```

## ```/getStatus (int)motorID```
- motorID: 1-8, 255

タイミング：常時

モータドライバ(PowerSTEP01)のステータスを取得します。ステータスにはモータやアラーム、スイッチの状態などが含まれます。
```
返答:
/status (int)motorID (int)status
```
- status: 16bitのSTATUSレジスタ

## ```/setLowSpeedOptimizeThreshold (int)motorID (float)lowSpeedOptimizationThreshold```
- motorID: 1-8, 255
- lowSpeedOptimizationThreshold: 0.0 - 976.3 [step/s]

タイミング：モータ停止時 

下記の```/lowSpeedOptimizeThreshold```と同じ返答があります。

## ```/getLowSpeedOptimizeThreshold (int)motorID```
- motorID: 1-8, 255

タイミング：常時
```
返答:
/lowSpeedOptimizeThreshold (int)motorID (float)lowSpeedOptimizeThreshold
```

# アラームの設定
## ```/enableThermalStatusReport (int)motorID (bool)enable```
タイミング：常時

指定したモータの温度状態(thermalStatus)に変化があったら自動で下記のメッセージを送信します。
```
/thermalStatus (int)motorID (int)thermalStatus
```
- motorID : モータのID (1-8)
- thermalStatus : 0-3

| thermalStatus | Thermal status |
| --- | --- |
| 0,1 | thermal shutdown 状態 | 
| 2 | thermal warning 状態 | 
| 3 | 通常状態 | 

## ```/enableOverCurrentReport (int)motorID (bool)enable```
タイミング：常時

指定したモータが過電流状態(OCD, Over Current Detection)になったら自動で下記のメッセージを送信します。
```
/overCurrent (int)motorID
```
- motorID : モータのID (1-8)

過電流状態になった場合は、自動でHiZ状態になります。閾値は```/setOverCurrentThreshold```で設定できます。

## ```/setOverCurrentThreshold (int)motorID (int)OCD_TH```
タイミング：常時
- motorID: 1-8, 255
- OCD_TH: 0-15

過電流の閾値を設定します。閾値は下記のようになっていて、375mAから6Aまで、375mA刻みで設定します。
| OCD_TH | Overcurrent detection threshold |
| --- | --- |
| 0 | 375mAmA |
| 1 | 750mA |
| ... | ... |
| 14 | 5.625A |
| 15 | 6A |

下記の```/getOverCurrentThreshold```と同じ返答があり、実際の設定値を確認できます。

## ```/getOverCurrentThreshold (int)motorID```
タイミング：常時

過電流の閾値を取得します。
```
返答:
/overCurrentThreshold (int)motorID (float)overCurrentThreshold
```
- overCurrentThreshold: 閾値をmA単位であらわしたものです。

## ```/enableStallReport (int)motorID (bool)enable```
タイミング：常時

指定したモータでストール（脱調）が検出された場合、自動で下記のメッセージを送信します。
```
/stall (int)motorID
```
- motorID : モータのID (1-8)

閾値は```/setStallThreshold```で設定できます。

## ```/setStallThreshold (int)motorID (int)STALL_TH```
- motorID: 1-8, 255
- STALL_TH: 0-127

タイミング：常時

ストール検出の閾値を設定します。
閾値は下記のようになっていて、31.25mAから4Aまで、31.25mA刻みで設定します。
| STALL_TH | Stall detection threshold |
| --- | --- |
| 0 | 32.25mA |
| 1 | 62.5mA |
| ... | ... |
| 126 | 3.969A |
| 127 | 4A |

下記の```/getStallThreshold```と同じ返答があり、実際の設定値を確認できます。

## ```/getStallThreshold (int)motorID```
タイミング：常時

ストール検出の閾値を取得します。
```
返答:
/stallThreshold (int)motorID (float)stallThreshold
```
- stallThreshold: 閾値をmA単位であらわしたものです。

# スピードプロファイル
## ```/setMaxSpeed (int)motorID (float)maxSpeed```
- motorID: 1-8, 255
- maxSpeed: 15.25 - 15610 [step/s]

タイミング：常時

スピードプロファイルの最大速さを設定します。

## ```/setAcc (int)motorID (float)acc```
- motorID: 1-8, 255
- acc: 14.55 - 59590 [step/s/s]

タイミング：モータ停止時

スピードプロファイルの加速度を設定します。

## ```/setDec (int)motorID (float)dec```
- motorID: 1-8, 255
- dec: 14.55 - 59590 [step/s/s]

タイミング：モータ停止時

スピードプロファイルの減速度 (deceleration) を設定します。


## ```/setSpeedProfile (int)motorID (float)acc (float)dec (float)maxSpeed```
- motorID: 1-8, 255
- acc: 14.55 - 59590 [step/s/s]
- dec: 14.55 - 59590 [step/s/s]
- maxSpeed: 15.25 - 15610 [step/s]

タイミング：モータ停止時

スピードプロファイルのacc, dec, maxSpeedをまとめて設定します。


## ```/getSpeedProfile (int)motorID```
- motorID: 1-8, 255

タイミング：常時

スピードプロファイルのacc, dec, maxSpeedをまとめて取得します。
```
返答:
/speedProfile (int)motorID (float)acc (float)dec (float)maxSpeed
```

## ```/setFullstepSpeed (int)motorID (float)fullstepSpeed```
- motorID: 1-8, 255
- fullstepSpeed: 7.63-15625 [step/s]

タイミング：常時

マイクロステッピングモードが自動でフルステップモードに切り替わる閾値を設定します。

# KVAL
## ```/setKVAL (int)motorID (int)holdKVAL (int)runKVAL (int)accKVAL (int)setDecKVAL```
- motorID: 1-8, 255
- holdKVAL: 0-255
- runKVAL: 0-255
- accKVAL: 0-255
- setDecKVAL: 0-255

タイミング：常時

KVAL4種をまとめて設定します。

## ```/getKVAL (int)motorID```
- motorID: 1-8, 255

タイミング：常時

KVAL4種をまとめて取得します。
```
返答:
/kval (int)motorID (int)holdKVAL (int)runKVAL (int)accKVAL (int)setDecKVAL
```
## ```/setHoldKVAL (int)motorID (int)holdKVAL```
- motorID: 1-8, 255
- holdKVAL: 0-255

タイミング：常時

停止時のKVALのみを設定します。

## ```/setRunKVAL (int)motorID (int)runKVAL```
- motorID: 1-8, 255
- setRunKVAL: 0-255

タイミング：常時

一定速運転時のKVALのみを設定します。

## ```/setAccKVAL (int)motorID (int)accKVAL```
- motorID: 1-8, 255
- accKVAL: 0-255

タイミング：常時

加速時のKVALのみを設定します。

## ```/setDecKVAL (int)motorID (int)decKVAL```
- motorID: 1-8, 255
- decKVAL: 0-255

タイミング：常時

減速時のKVALのみを設定します。


# 原点復帰

## ```/goUntil (int)motorID (bool)ACT (float)speed```
- motorID: 1-8, 255
- ACT: 0-1
- speed: -15625 - 15625 [step/s]

タイミング：常時

指定の速度で回転し、HOMEスイッチ端子が閉状態になるとACTの値に応じた処理を行います。

| ACT | 処理 |
| --- | --- |
| 0 | ABS_POSレジスタをリセットします |
| 1 | ASB_POSレジスタの内容をMARKレジスタにコピーします |

その後softStopしますが、```/setSwMode```コマンドでSW_MODEが0に設定されていると、softStopではなくhardStopになります。このコマンドは、モータが停止するまでBUSY状態を保ちます。

## ```/releaseSw (int)motorID (bool)ACT (bool)DIR```
- motorID: 1-8, 255
- ACT: 0-1
- DIR: 0-1

タイミング：常時

指定方向にminimum speed（初期状態では5[step/s]）で回転し、HOMEスイッチ端子が開状態になると、ACTの値に応じた処理を行います。ACTの処理内容は```/goUntil```と同じです。その後hardStopします。
| DIR | 方向 |
| --- | --- |
| 1 | 正転方向 |
| 0 | 逆転方向 |

## ```/getHomeSw (int)motorID```
- motorID: 1-8, 255

タイミング：常時

HOMEスイッチの状態を取得します。
```
返答:
/homeSw (int)motorID (bool)swState
```
| swState | 状態 |
| --- | --- |
| 0 | Open, 反応していない状態 |
| 1 | Closed, 反応している状態 | 

## ```/goHome (int)motorID```
- motorID: 1-8, 255

タイミング：BUSY解除時

HOME位置までスピードプロファイルに従って移動します。

## ```/goMark (int)motorID```
- motorID: 1-8, 255

タイミング：BUSY解除時

MARK位置までスピードプロファイルに従って移動します。

## ```/setMark (int)motorID (int)mark```
- motorID: 1-8, 255

タイミング：常時

markを任意の位置に設定します。

## ```/getMark (int)motorID```
- motorID: 1-8, 255

タイミング：常時

MARKの位置を取得します。
```
返答:
/mark (int)motorID (int)mark
```

# 座標
## ```/resetPos (int)motorID```
- motorID: 1-8, 255

タイミング：常時

ABS_POSレジスタを0にリセットします。現在位置をHOMEに設定するのと同等の操作です。

## ```/setPosition (int)motorID (int)newPosition```
- motorID: 1-8, 255
- newPosition: -2,097,152 - 2,097,151

タイミング：モータ停止時

ABS_POSレジスタを指定座標に書き換えます。現在のモータ位置が指定座標になります。

## ```/getPosition (int)motorID```
- motorID: 1-8, 255

タイミング：常時

ABS_POSレジスタの内容（現在位置）を取得します。
```
返答:
/position (int)motorID (int)ABS_POS
```

# モータ制御
## ```/run (int)motorID (float)speed```
- motorID: 1-8, 255
- speed: -15625 - 15625 [step/s]

モータを指定速度で回転させます。事前に設定したスピードプロファイルの加速度に従って加速します。指定する回転速さは、maxSpeedを超えるとmaxSpeedでリミットされます。指定速度に到達するまではBUSY状態になります。

タイミング：常時

## ```/move (int)motorID (int)step```
- motorID: 1-8, 255

タイミング：モータ停止時

事前に設定したスピードプロファイルに従って、指定ステップ数移動します。指定ステップ数を移動し終わるまではBUSY状態になります。

## ```/goTo (int)motorID (int)position```
- motorID: 1-8, 255
- position: -2,097,152 - 2,097,151

タイミング：常時
事前に設定したスピードプロファイルにしたがって、指定位置まで最短経路で移動します。指定位置まで移動し終わるまではBUSY状態になります。

※ドライバ内部では -2,097,152 と 2,097,151 は1周して隣り合った位置になっています。

## ```/goToDir (int)motorID (bool)DIR (int)position```
- motorID: 1-8, 255
- DIR: 0-1
- position: -2,097,152 - 2,097,151

タイミング：常時
事前に設定したスピードプロファイルにしたがって、指定位置まで指定方向で移動します。指定位置まで移動し終わるまではBUSY状態になります。

# 停止と励磁解除
## ```/softStop (int)motorID```
- motorID: 1-8, 255

タイミング：常時

スピードプロファイルに従って減速したのち、モータを励磁したまま停止します。モータが停止するまではBUSY状態になります。もともとHiZ状態だった場合は、停止したままモータが励磁します。

サーボモードだった場合は解除されます。

## ```/hardStop (int)motorID```
- motorID: 1-8, 255

タイミング：常時

モータを即時停止し、励磁したままにします。モータが停止するまではBUSY状態になります。もともとHiZ状態だった場合は、停止したままモータが励磁します。

サーボモードだった場合は解除されます。

## ```/softHiZ (int)motorID```
- motorID: 1-8, 255

タイミング：常時

スピードプロファイルに従って減速したのち、モータを停止して励磁を解除します。励磁が解除されるとHiZ状態になります。モータが停止するまではBUSY状態になります。

サーボモードだった場合は解除されます。

## ```/hardHiZ (int)motorID```
- motorID: 1-8, 255

タイミング：常時

モータを即時停止し、励磁を解除します。励磁が解除されるとHiZ状態になります。モータが停止するまではBUSY状態になります。

サーボモードだった場合は解除されます。

# servo mode
## ```/enableServoMode (int)motorID (bool)enable```
- motorID: 1-8, 255
- enable: 0-1

タイミング：常時

サーボモード（位置追従モード）をオンオフします。


## ```/setKp (int)motorID (float)kP```
- motorID: 1-8, 255
- kP: 位置比例制御係数

タイミング：常時

## ```/setTargetPosition (int)motorID (int)position```
- motorID: 1-8, 255
- position: -2,097,152 - 2,097,151

タイミング：常時

サーボモードの目標位置を設定します。

## ```/setTargetPositionList (int)position1 (int)position2 (int)position3 (int)position4 (int)position5 (int)position6 (int)position7 (int)position8 ```
- position[1-8]: -2,097,152 - 2,097,151

タイミング：常時

サーボモードの目標位置を8軸分まとめて設定します。
