チートに使われる懸念のあるものは公開しません。  
## ShellExecute
debug.ShellExecute(path)  
指定したファイルを実行する。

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
