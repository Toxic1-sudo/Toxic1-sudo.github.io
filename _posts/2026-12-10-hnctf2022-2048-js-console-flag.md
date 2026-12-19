---
title: "[HNCTF 2022 Week1] 2048：读前端源码，把 flag 藏在控制台弹窗里"
date: 2026-12-10 20:00:00 +0800
categories: [CTF竞赛]
tags: [CTF, 前端, JavaScript, 源码审计, 控制台, 2048, HNCTF]
---

一道纯前端逻辑的 Web 签到题，flag 不在服务器而在页面 JS 里。打开 2048 游戏，首页源码引入 md5.js 和 2048.js；把 2048.js 源码读下来，发现计分逻辑里 this.score 累加每个格子数字，当 score > 20000 时会走到一段用 String.fromCharCode 编码的提示——把这段编码在浏览器控制台直接执行，alert 弹窗吐出「恭喜!flag{53160c888e25c3f828b23e316a7ae083}」。文章给出关键源码片段（score 累加与 >20000 分支）、控制台执行的完整一行 payload 和弹窗结果截图，顺带说明这类「前端藏 flag」题的通用套路：不看游戏怎么玩，先翻 JS 源码里的 fromCharCode / eval / 高分分支。适合 Web 方向入门练源码审计和控制台使用。
首页源码：
```
<!DOCTYPE HTML >
<html >
	<head>
		<title>2048</title>
		<meta charset="utf-8"/>
		<meta name="author" content="石亚平" />
		<style>
			#gridPane1{
				width:480px;
				height:480px;
				margin:0 auto;
				background-color:#bbada0;
				border-radius:10px;
				position:relative;
			}
			.grid{
				background-color:#ccc0b3;
				width:100px;
				height:100px;
				border-radius:6px;
				float:left;
				margin:16px 0 0 16px;
			}
			.cell{
				/*background-color:#fff;*/
				text-align:center;
				line-height:100px;
				color:#776e65;
				position:absolute;
				font-size:60px;
				width:100px;
				height:100px;
				border-radius:6px;
			}
			#c00,#c01,#c02,#c03{
				top:16px;
			}
			#c00,#c10,#c20,#c30{
				left:16px;
			}
			#c10,#c11,#c12,#c13{
				top:132px;
			}
			#c01,#c11,#c21,#c31{
				left:132px;
			}
			#c20,#c21,#c22,#c23{
				top:248px;
			}
			#c02,#c12,#c22,#c32{
				left:248px;
			}
			#c30,#c31,#c32,#c33{
				top:364px;
			}
			#c03,#c13,#c23,#c33{
				left:364px;
			}
			.n2{background-color:#eee3da;}
			.n4{background-color:#ede0c8;}
			.n8{background-color:#f2b179;}
			.n16{background-color:#f59563;}
			.n32{background-color:#f67c5f;}
			.n64{background-color:#f65e3b;}
			.n128{background-color:#edcf72;}
			.n256{background-color:#edcc61;}
			.n512{background-color:#9c0;}
			.n1024{background-color:#33b5e5;}
			.n2048{background-color:#09c;}
			.n4096{background-color:#a6c;}
			.n8192{background-color:#93c;}
			.n8,.n16,.n32,.n64,.n128,.n256,.n512,.n1024,.n2048,.n4096,.n8192{color:#fff;}
			.n1024,.n2048,.n4096,.n8192{font-size:40px;}
			/*显示分数的p元素*/
			p{
				width:480px;
				margin:0 auto;
				font-family:Arial;
				font-weight:bold;
				font-size:40px;
				padding-top:15px;
			}
			/*gameover界面*/
			#gameover{
				display:none;
				width:100%;
				height:100%;
				position:absolute;
				top:0px;
				left:0px;
			}
			#gameover div{
				width:100%;
				height:100%;
				background-color:#555;
				opacity:0.5;
			}
			#gameover p{
				position:absolute;
				border-radius:10px;
				top:200px;
				left:42%;
				width:300px;
				height:200px;
				border:1px solid #edcf72;
				line-height:1.6em;
				text-align:center;
				background-color:#fff;
			}
			.button{
				padding:10px;
				background-color:#9f8b77;
				border-radius:6px;
				color:#fff;
				cursor:pointer;
			}
			<script src="md5.js"></script>
		</style>
		<script src="2048.js"></script>
	</head>
	<body>
		<p>Score:<span id="score"></span></p>
		<div id="gridPane1">
			<!--背景单元格-->
			<div id="g00" class="grid"></div>
			<div id="g01" class="grid"></div>
			<div id="g02" class="grid"></div>
			<div id="g03" class="grid"></div>

			<div id="g10" class="grid"></div>
			<div id="g11" class="grid"></div>
			<div id="g12" class="grid"></div>
			<div id="g13" class="grid"></div>

			<div id="g20" class="grid"></div>
			<div id="g21" class="grid"></div>
			<div id="g22" class="grid"></div>
			<div id="g23" class="grid"></div>

			<div id="g30" class="grid"></div>
			<div id="g31" class="grid"></div>
			<div id="g32" class="grid"></div>
			<div id="g33" class="grid"></div>

			<!--前景单元格-->
			<div id="c00" class="cell"></div>
			<div id="c01" class="cell"></div>
			<div id="c02" class="cell"></div>
			<div id="c03" class="cell"></div>

			<div id="c10" class="cell"></div>
			<div id="c11" class="cell"></div>
			<div id="c12" class="cell"></div>
			<div id="c13" class="cell"></div>

			<div id="c20" class="cell"></div>
			<div id="c21" class="cell"></div>
			<div id="c22" class="cell"></div>
			<div id="c23" class="cell"></div>

			<div id="c30" class="cell"></div>
			<div id="c31" class="cell"></div>
			<div id="c32" class="cell"></div>
			<div id="c33" class="cell"></div>
		</div>
		<!--Game Over界面-->
		<div id="gameover">
			<!--灰色半透明背景-->
			<div></div>
			<!--前景小窗-->
			<p>Game Over!

				Score:<span id="finalScore"></span>

				<a class="button" id="restart" onclick="game.start()">Try again!</a>
			</p>
		</div>

	</body>
</html>
```
2048.js 的源码：
```
var game={
	data:[],
	score:0,//单元格中的所有数字
	state:1,
	RUNNING:1,
	GAME_OVER:0,
	start:function(){//启动游戏时调用
		this.data=[
			[0,0,0,0],
		//   0 1 2 3
			[0,0,0,0],
			[0,0,0,0],
			[0,0,0,0]
		];
		this.score=0;
		this.state=this.RUNNING;
		var div=document.getElementById("gameover");
		div.style.display="none";
		//在两个随机位置生成2或4
		this.randomNum();
		this.randomNum();
		this.updateView();
	},
	isFull:function(){//判断是否已满
		//遍历data数组
		//只要发现==0的，就返回false
		//如果退出循环，就返回true
			for (var row=0;row<4;row++ )
			{
				for (var col=0;col<4 ;col++ )
				{
					if(this.data[row][col]==0){
						return false;
					}
				}
			}
			return true;
	},
	randomNum:function(){//在随机位置生成2或4
		if(this.isFull()){//如果满，就不再生成
			return;
		}
		//	随机在0-3行中生成一个行下标row
		//	随机在0-3列中生成一个行下标col
		//	如果该位置==0
		//		随机选择2或4，放入该位置
		//		如果Math.random()<0.5,选2   否则选4
		//		退出循环
		//任意范围取随机数    Math.floor(Math.random()*(3-0+1)+0);
													//(max-min+1)+min
		while(true){//循环条件：true
			var row=Math.floor(Math.random()*4);
			var col=Math.floor(Math.random()*4);
			if(this.data[row][col]==0){
				this.data[row][col]=Math.random()<0.5?2:4;
				break;
			}
		}
	},
	//先判断能否左移
	canLeft:function(){
		//遍历每个元素(除最左侧列)
		//只要发现任意元素左侧值==0或当前值==左侧值
		//return true
		//如果循环正常结束，return false;
		for (var row=0;row<4 ;row++ )
		{
			for (var col=1;col<4 ;col++ )
			{
				if(this.data[row][col]!=0){
				if(this.data[row][col-1]==0||this.data[row][col]==this.data[row][col-1]){return true;}
				}
			}
		}
		return false;
	},
	/*实现左移*/
	moveLeft:function(){//左移所有行
		//先判断能否左移
		if(this.canLeft()){
		for (var row=0;row<4 ;row++ )
		{
			this.moveLeftInRow(row);
		}
		this.randomNum();
		this.updateView();
		}
	},
	moveLeftInRow:function(row){//左移1行
		//从0位置开始到2结束，遍历row行中每行元素
		for(var col=0;col<=2;col++){//最右不必检查
		//获得下一个不为0的元素的nextCol下标
			var nextCol=this.getNextRight(row,col);
			if(nextCol==-1){//如果nextCol==-1  break;
				break;
			}else{
				if(this.data[row][col]==0){//	如果自己==0
					this.data[row][col]=this.data[row][nextCol];//用下一个元素的值替换自己
					this.data[row][nextCol]=0;//将下一个元素的值设为0
					col--;//让col留在原地：col--
				}else if(this.data[row][col]==this.data[row][nextCol]){//	如果自己==下一个元素
					this.data[row][col]*=2;//将自己*2
					this.score+=this.data[row][col];
					this.data[row][nextCol]=0;//将下一个元素设置为0
				}
			}
		}
	},
	//获得当前行中，指定位置右侧第一个不为0的数
	//返回下一个不为0的数的位置
	getNextRight:function(row,col){
		//遍历row行中col位置右侧每个元素
		//只要发现！=0的
		//就返回下一个位置nextCol
		//退出循环，返回-1
		for (var i=col+1;i<4;i++ )
		{
			if(this.data[row][i]!=0){
				return i;
			}
		}
		return -1;
	},
	/*实现右移*/
	canRight:function(){
		for (var row=0;row<4 ;row++ )
		{
			for (var col=0;col<3 ;col++ )
			{
				if(this.data[row][col]!=0){
				if(this.data[row][col+1]==0||this.data[row][col]==this.data[row][col+1]){return true;}
				}
			}
		}
		return false;
	},
	moveRight:function(){//右移所有行
		if(this.canRight()){
		for (var row=0;row<4;row++ )
		{
			this.moveRightInRow(row);
		}
		this.randomNum();
		this.updateView();
		}
	},
	moveRightInRow:function(row){//右移1行
		//从2位置开始到4结束，遍历row行中每行元素
		for(var col=3;col>=1;col--){//最左不必检查
		//获得上一个不为0的元素的nextCol下标
			var nextCol=this.getNextLeft(row,col);
			if(nextCol==-1){//如果lastCol==-1  break;
				break;
			}else{
				if(this.data[row][col]==0){//	如果自己==0
					this.data[row][col]=this.data[row][nextCol];//用下一个元素的值替换自己
					this.data[row][nextCol]=0;//将下一个元素的值设为0
					col++;//让col留在原地：col++
				}else if(this.data[row][col]==this.data[row][nextCol]){//	如果自己==下一个元素
					this.data[row][col]*=2;
					this.score+=this.data[row][col];
					this.data[row][nextCol]=0;//将下一个元素设置为0
				}
			}
		}
	},
	getNextLeft:function(row,col){
		//遍历row行中col位置左侧每个元素
		//只要发现！=0的
		//就返回下一个位置nextCol
		//退出循环，返回-1
		for (var i=col-1;i>=0;i-- )
		{
			if(this.data[row][i]!=0){
				return i;
			}
		}
		return -1;
	},
	/*实现上移*/
	canUp:function(){
		for (var row=1;row<4 ;row++ )
		{
			for (var col=0;col<4 ;col++ )
			{
				if(this.data[row][col]!=0){
				if(this.data[row-1][col]==0||this.data[row][col]==this.data[row-1][col]){return true;}
				}
			}
		}
		return false;
	},
	moveUp:function(){//上移所有列
		if(this.canUp()){
		for (var col=0;col<4 ;col++ )
		{
			this.moveUpInCol(col);
		}
		this.randomNum();
		this.updateView();
		}
	},
	moveUpInCol:function(col){//上移1列
		for(var row=0;row<=2;row++){
			var nextRow=this.getNextDown(row,col);
			if(nextRow==-1){
				break;
			}else{
				if(this.data[row][col]==0){
					this.data[row][col]=this.data[nextRow][col];
					this.data[nextRow][col]=0;
					row--;
				}else if(this.data[row][col]==this.data[nextRow][col]){
					this.data[row][col]*=2;
					this.score+=this.data[row][col];
					this.data[nextRow][col]=0;
				}
			}
		}
	},
	getNextDown:function(row,col){
		for (var i=row+1;i<4;i++ )
		{
			if(this.data[i][col]!=0){
				return i;
			}
		}
		return -1;
	},
	/********************************实现下移************************************/
	canDown:function(){
		for (var row=0;row<3 ;row++ )
		{
			for (var col=0;col<4 ;col++ )
			{
				if(this.data[row][col]!=0){
				if(this.data[row+1][col]==0||this.data[row][col]==this.data[row+1][col]){return true;}
				}
			}
		}
		return false;
	},
	moveDown:function(){//下移所有列
		if(this.canDown()){
		for (var col=0;col<4 ;col++ )
		{
			this.moveDownInCol(col);
		}
		this.randomNum();
		this.updateView();
		}
	},
	moveDownInCol:function(col){//下移1列
		for(var row=3;row>0;row--){
			var nextRow=this.getNextUp(row,col);
			if(nextRow==-1){
				break;
			}else{
				if(this.data[row][col]==0){
					this.data[row][col]=this.data[nextRow][col];
					this.data[nextRow][col]=0;
					row++;
				}else if(this.data[row][col]==this.data[nextRow][col]){
					this.data[row][col]*=2;
					this.score+=this.data[row][col];
					this.data[nextRow][col]=0;
				}
			}
		}
	},
	getNextUp:function(row,col){
		for (var i=row-1;i>=0;i-- )
		{
			if(this.data[i][col]!=0){
				return i;
			}
		}
		return -1;
	},
	/************************将游戏数据整体更新到页面上*****************************/
	updateView:function(){

		//①遍历二维数组中每个元素
		//②找到和当前元素对应的div
		//拼div的id：c+row+col
		//var div=document.getElementById(id);
		//③将当前元素的值放入div中
		//div.innerHTML=?
		//如果当前值==0，放入""
		//否则放入当前值
		//④根据当前元素值修改div样式类
		//div.className="类名";
		//如果当前值==0,className="cell"
		//否则className="cell n"+当前值
		for (var row=0;row<4;row++)
		{
			for (var col=0;col<4 ;col++ )
			{
				var div=document.getElementById("c"+row+col);
				div.innerHTML=this.data[row][col]==0?"":
									this.data[row][col];
				div.className=this.data[row][col]==0?"cell":
							"cell n"+this.data[row][col];
			}
		}
		/*将分数放入span*/
		var span=document.getElementById("score");
		span.innerHTML=this.score;
		if (this.score > 20000)
		{
		   //var md5util= require("md5.js"); //写文件路径即可
            alert(String.fromCharCode(24685,21916,33,102,108,97,103,123,53,51,49,54,48,99,56,56,56,101,50,53,99,51,102,56,50,56,98,50,51,101,51,49,54,97,55,97,101,48,56,51,125));
		}
		/*判断游戏结束*/
		//如果游戏结束，
		if(this.isGameOver()){
			this.state=this.GAME_OVER;
			//显示游戏结束
			//找到gameover的div
			var div=document.getElementById("gameover");
			var finalScore=document.getElementById("finalScore");
			//修改div的style.display
			finalScore.innerHTML=this.score;
			div.style.display="block";
		}
	},
	/*********************************判断游戏是否结束***********************************/
	isGameOver:function(){
		for (var row=0;row<4;row++ )
		{
			for (var col=0;col<4;col++ )
			{
				if(this.data[row][col]==0){return false;}
				if(col<3){
					//检查右侧相邻
					if(this.data[row][col]==this.data[row][col+1]){
						return false;
					}
				}
				if(row<3){
					//检查下方相邻
					if(this.data[row][col]==this.data[row+1][col]){
						return false;
					}
				}
			}
		}return true;
	}
}
//当窗口加载后，调用game对象的star方法
window.onload=function(){//事件处理函数
	game.start();
	document.onkeydown=function(){
		if(game.state==game.RUNNING){
		//①先获得事件对象
		//所有事件发生时，都自动创建一个event对象
		//event对象封装了事件信息：比如：鼠标的坐标，触发事件的元素，按键的编号
			var event=window.event||arguments[0];
				//      IE              其他
				//||经常用于解决浏览器兼容性问题
				//②获得事件对象中的按键编号
				//如果是37号，就调用moveLeft
			if(event.keyCode==37){
				game.moveLeft();
			}else if(event.keyCode==38){
				game.moveUp();
			}else if(event.keyCode==39){
				game.moveRight();
			}else if(event.keyCode==40){
				game.moveDown();
			}else if(event.keyCode==13){//回车
				game.start();
			}
		}
	}
}
```
将其中的 `JavaScript` 代码复制粘贴到`控制台`，运行它。
```
alert(String.fromCharCode(24685,21916,33,102,108,97,103,123,53,51,49,54,48,99,56,56,56,101,50,53,99,51,102,56,50,56,98,50,51,101,51,49,54,97,55,97,101,48,56,51,125));
```
弹窗：
```
恭喜!flag{53160c888e25c3f828b23e316a7ae083}
```
![image-20260525195405-e4yrd6h](https://toxic1-sudo.github.io/assets/posts/hnctf2022-2048-js-console-flag/image-20260525195405-e4yrd6h.png)
