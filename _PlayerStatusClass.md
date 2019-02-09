※プロパティ※<br>
<br>
const int StartCount = 0;<br>
public int DefaultBallPoint = 3; // デフォルトの残機数<br>
public int ball; // 玉の残機数<br>
public int score; // プレイヤーのスコアを保存する<br>
public int selectedCharacter; // 選択したキャラクターID<br>
public int hitCounter; // キャラクターへのヒット数<br>
<br>
<br>
// スコアの追加を行う<br>
int UpdateScore(int ScorePoint)<br>
スコアの合計を返します。<br>
<br>
// ボール（残機）の増減を行う<br>
public int LifePointUpDate(int managementBall)<br>
現在の残機を返します。