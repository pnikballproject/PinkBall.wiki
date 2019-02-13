# Stageの仕様について<br>

ステージのサイズは　→<a href="https://github.com/pnikballproject/PinkBall/wiki/ScreenSize">Screen Size</a><br>
<br>
ステージはX Y　方向の平面を基盤にしてz軸方向への傾きはなし<br>
（斜めではなく垂直に配置する）<br>
重力はデフォルト値で　上から下に玉が落ちる仕様にします。<br>
玉は基本的にZ軸を固定します。<br>
（ギミック作動時にスクリプトから解除などは適宜）<br>
<br>
オブジェクトはコリジョンが水平にならないように、y軸に0.1～1度程度傾けて積みを回避します。<br>