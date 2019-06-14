チートに使われる懸念のあるものは公開しません。 
## TestIncreaseMemory
debug.TestIncreaseMemory(size)  
メモリを無駄に確保する？  
* size
おそらく確保するメモリ量(bytes)
## DisableRenderMyPC
debug.DisableRenderMyPC()  
自キャラを非表示にする。クライアントサイドのみと思われる。  
これを使用すると、NPCにインタラクトできない。  
## TestPCModelPerformance
debug.TestPCModelPerformance()  
自キャラと同じActorをいくらか生成する。クライアントサイドのみかは不明。

## DumpRes
debug.DumpRes()  
その時点で読み込まれているリソースをダンプし、開く。

## RepeatZoneEnter
debug.RepeatZoneEnter()  
バラック⇔ゲームの遷移を繰り返す（危険）

## traceback
ret= debug.traceback()  
スタックトレースを取得
lua標準ライブラリ
* ret  
スタックトレース
## ReloadAddOnScp
debug.ReloadAddOnScp()  
アドオンスクリプトを読み込みなおす

## ShellExecute
debug.ShellExecute(path)  
指定したファイルを実行する。
* path  
ファイルパスおよび引数
## DrawFan
debug.DrawFan(x, y, z, vecx, vecz, angle, length)  
扇型のメッシュを描く。
継続時間約0.71秒  

* x,y,z  
原点座標  
* vecx,vecz  
方向ベクトル  
cos(θ),sin(θ)でも入れればいい  
* angle  
扇の角度(deg)  
__何故か2倍しないといけない__
* length  
扇の長さ
## DrawPos
debug.DrawPos(x, y, z, radius)  
円のメッシュを描く。
継続時間1フレーム  
* x,y,z  
原点座標 
* radius  
半径

## DrawSquare  
debug.DrawSquare(x, y, z, xx, yy, zz, width, duration)  
点Aから点Bを結ぶ、指定した幅の長方形状の線メッシュを描く。  
継続時間は任意
* x,y,z  
点A座標  
* xx,yy,zz  
点B座標  
* width  
線(長方形)の幅  
* duration  
継続時間(秒)
