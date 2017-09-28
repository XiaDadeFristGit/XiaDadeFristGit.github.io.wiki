<!doctype html>
<html>
<meta http-equiv="X-UA-Compatible" content="IE=Edge">
<head>
<meta charset="utf-8">
<title>无标题文档</title>
<style>
	body,div,ul,li,h2,span,a,p,img{margin: 0px;padding: 0px;font-size: 14px;font-family:"微软雅黑";color: #666666}
	img{border: 0px}
	body{background: #FFFFFF}
	a{text-decoration: none;color: #333}
	.auto_bn{width: 1920px;margin: 0 auto}
	.xuant{position: fixed;margin-top: 150px;margin-left: 1300px;transition-duration: 0.5s;z-index: 1000}
	.xuant_q{width: 170px;height: 80px;background: #f2f2f2;border-bottom: 1px solid #ccc}
	.xuant_w{float:left;margin-top: 30px;padding-left: 10px}
	.text{float:left;margin-top: 30px;margin-left: 30px;font-size: 14px;color: #666}
	#xuant_2{border-radius: 14px 0 0 0}
	#xuant_3{border-radius: 0 0 0 14px;border-bottom: none}
	.xuant:hover{ margin-left: 1200px; transform: 0.5s;}
	
	.clear{clear: both}
	ul,li{list-style: none}
	.auto{width: 960px;margin: 0 auto;}
	.header_top_box{width: 100%;height:50px;background: #0066B3;}
	.header_top_main{width: 960px;line-height: 50px;}
	.header_top_left{float: left}
	.header_top_left li{float: left;font-size: 16px;margin-right:12px;}
	.header_top_left li a{color: #1dd9e2;font-size: 16px}
	.header_top_left .se a{color: #FFFFFF;font-size: 16px;}
	.header_top_left li a:hover{color: #FFFFFF}
	.header_top_left .business_box .business {margin-top:10px;position: relative;}
	.business_text{background: url(images/hv_top.png);position: absolute;width: 141px;height: 28px;text-align: center;line-height: 28px;top: 1px;left: 80px;display: none;}
	.header_top_left .business_box .business .business_text a{font-size: 12px;color: #27FFF7;margin: 0 5px;width: 141px;height: 28px}
	.business_text a:hover{color: #FFFFFF}
	.business:hover .business_text{display:block;}
	.business_text li a:hover{color: #FFFFFF}
	.header_top_right li{float: right;font-size: 14px;color:#27FFF7;margin-left: 12px }
	.header_top_right li a{color: #1dd9e2;text-decoration: none;font-size: 14px}
	.header_top_right li a:hover{color: #FFFFFF}
	
	.header_box{height:81px;width: 100%;}
	.header{width: 960px;height: 80px;position: relative}
	.loge{margin-top:27px;float: left;margin-left: -400px;}
	.nav_text{float:left;height: 46px;}
	.nav_text:hover{background: #1693F1;}
	.sch{width: 72px;height: 18px;border: 1px solid #D4D4D4;float: left;margin-top: 35px;margin-left: -190px}
	.nav{float: left;margin-left: -100px}
	.nav_text{margin-top: 30px;margin-left: -4px}
	.nav_text a{text-decoration: none;font-size: 18px;color: #000000;padding: 0 14px}
	
	.sch_2{height: 47px;width: 50px; background: url(images/fdj.png) no-repeat center ;float:left;border-left: 1px solid #D2D2D2;margin-top: 20px;margin-left: 10px}
	
	.index_scorll{width:1010px;height:104px;padding-top: 40px;}
	.index_scorll_left{margin-top:15px;float: left}
	.index_scorll_right{float: right;margin-top: 15px}

	
	.index_scorll_li{width: 231px;float: left;margin-top: -20px;margin-right: 10px}
	.page{float: left}
	.index_scorll_top_text{float: left;width: 155px;height: 50px;line-height: 20px;margin-top: 10px}
	.index_scorll_top_text a{font-size: 14px;text-decoration: none;}
	.index_scorll_top_text .h2{font-size: 18px;}
	.index_scorll_botton{width: 230px;height: 28px;line-height: 26px;text-align: center;font-size: 16px;color: #333;background: #e9e9e9;border-radius: 4px;margin-top: 20px}
	.index_scorll_botton a{font-size: 16px;color: #333;text-decoration: none;line-height: 28px}
	
	.banner_q{width: 960px;margin-top: 50px}
	.banner_text{float: left;border-left: 8px solid #9F9F9F;}
	.banner_text span{font-size:32px;padding-right: 20px;color: #333;padding-left: 20px;}
	.banner_w{float:left;margin-top: 8px;position: relative}
	.banner_w_text{
	float: left;
	position: absolute;
	left: 16px;
	top: 6px;
}
	.banner_w_text span{color: #FFFFFF;font-size: 14px}

	.body_box{border-bottom:2px solid #C4C4C4;width: auto;height:40px;}
	.body_box_top{width: 960px;height: 40px;margin-bottom: 30px}
	.body_box_top_text{float: right;padding-bottom: 20px}
	.body_box_top_text a{font-size: 18px;text-decoration: none;padding:0 15px 0 15px;color: #333;line-height:40xp;padding-bottom: 14px}
	.body_box_top_text a:hover{color: #0066B3;border-bottom: 4px solid #0066B3 }
	.body_index{width: auto;height: 386px;color: #333;}
	.body_index_main{widows: 960px;height: 385px;}
	.main_left{float: left;margin-top: 30px}
	.main_left_1{float: left;padding-right: 40px;}
	.main_left_1 a{text-decoration: none;font-size: 18px;line-height: 2.0;color: #333;}
	.main_left_1 p{font-size: 14px;color: #666;line-height: 1.5}
	
	
	.main_letf_botton{margin-top: 20px}
	
	.main_letf_botton li{float: left;margin-right: 20px;margin-top: 40px}
	.main_line{width: auto;background: #efefef}
	.main_line_w{float: left;margin-top: 25px;margin-right: 25px}
	.main_line_w a{font-size: 14px;line-height: 70px; cursor: pointer;color: #333;}
	.main_line_w a:hover{color:#175BE4}
	.body_main_middle{width: 960px;margin-top: 20px;}
	.main_page_left{float: left;}
	.main_page_right{float:left;width: 360px;height: 62px;margin-left: 40px}
	.main_right_li{float: left}
	.main_right_text{float:left;line-height: 2.0}
	.main_right_text a{color: #333;font-size: 18px;}
	.main_right_li{margin-top: 20px}
	.main_right_text{margin-top: 20px}
	.main_line_w_text{float: left;margin-top: 20px;padding-right: 40px}
	.main_line_w_text a{line-height: 18px;}
	.page_1{float: right}
	#main_line_w{padding-top: 30px}
	.body_main_footer{width: 960px;}
	.main_footer_btn{width: 120px;height: 30px;background:#0667DB;text-align: center;margin-top:60px;border-radius: 4px}
	.main_footer_btn:hover{background:#2968AB}
	
	.main_footer_btn a{color: #FFFFFF;line-height: 30px}
	.footer_li{float: left}
	#footer_li{margin-left: 20px}
	.main_old{width: 960px;}
	.old_top{text-align: center;margin-top: 40px;line-height: 100px; background:url(images/line2.png) no-repeat bottom center}
	.old_top a{color: #ff9900;font-size: 24px;}
	.old_text{width: 475px;height: 80px;text-align: center;float:left;margin-left:20px;line-height: 30px}
	.old_text a{color: #333;font-weight: bold}
	.old_text a:hover{color: #0066b3}
	
	.index_scorll_left_1{margin-top:30px;float: left;margin-left:200px }
	.index_scorll_right_1{float: right;margin-top: 30px;margin-right: 200px}
	.footer_bottun{width:100%;background: #eeeeee;height: 260px;margin-top: 60px }
	.footer_bottun_li{width: 320px; padding-right: px;float: left}
	.f_top a:hover{color: #1975ba;}
	.date{float: left}
	.big_day{font-size: 18px;border-bottom: 1px solid #bfbfbf;color: #333;}
	.short_mot{color: #333;}
	.top{float: left;margin-left: 10px}
	.footer_text_top a{font-size: 18px}
	.footer_text_bottun{margin-top: 10px}
	.footer_down{background: #025a9d;height: 50px;}
	.footer_bottun_2{background: #0066b3;height: 160px}
	.footer_down_top li{float: left;margin-top: 8px;}
	.footer_down_top li a{font-size: 14px;color: #1dd9e2;margin-right: 20px}
	#li{margin-top: 14px}
	.footer_down_top li a:hover{color: #FFFFFF}
	.footer_down_right{float: right;margin-top: 14px}
	.footer_down_right a{color: #1dd9e2;}
	.footer_down_right a:hover{color: #FFFFFF}
	.footer_down_bottun{width: 960px;}
	
	.down_page2{float: right;padding-left: 36px;margin-top: 60px}
	.down_page{float: left;margin-top: 60px}
	.down_text{width: 564px;float: left;margin-top: 60px;margin-left: 20px;color: #FFFFFF}
	.down_text span{padding-right:30px;color: #FFFFFF}
	
	.nav_text{position: relative;z-index: 89;}
	.nav_text:hover .xiala{display: block}
	
	
	
	.xiala{
	width: 960xp;
	position: absolute;
	display: none;
	left: -298px;
	top: 46px;
	}
	.clear{clear: both}
	.xiala_top{width: 960px;height: 312px; background:#f8f8f8;border-top: 2px solid #1693f1}
	.xiala_bottun{width: 960px;height: 52px;background:#E5E5E5;}
	a{text-decoration: none;font-size: 14px;color: #333}
	
	.xiala_left{float: left;margin: 60px 0  0 10px}
	.xiala_main{width: 670px;height: 290px;border-right: 1px solid #8D8D8D;float: left}
	.main_top{;height: 42px;margin:40px 0 0 0px;float: left}
	.main_title{float: left;margin-right: 100px;}
	.main_top span{padding-right: 10px;color: #1693f1;font-size: 14px;}
	.xiala_text{float: left;}
	.main_midder_2{float: left;margin-right: 20px;margin-top: -20px}
	.main_midder{float: left;}
	.main_midder_li a:hover{color:#2752C8}
	.main_midder_1{float: left;}
	.main_midder_li{line-height: 3.0;}
	
	.xiala_page{float: left;margin: 15px;margin-right: 40px;margin-left: 30px}
	.xiala a{font-size: 14px;color: #333}
	.xiala_bottun_li a{font-size: 12px}
	.xiala_bottun_li a:hover{color:#2752C8}
	#main_midder_1{margin-left:-10px;margin-right: -30px}
	
	.qurck_link{
	z-index: 66;
	width: 274px;
	height: 56px;
	background: url(images/20151225162619192799.png)no-repeat center;
	text-indent: 5px;
	position: absolute;
	top: 81px;
	}
	.select{width:160px;display: inline;float: left;position: relative;margin-left: 10px;margin-top: 6px}
	.clear{clear: both}
	.select_value{background:url(images/select.png) no-repeat right ;
     cursor: default;
	display: block;
	height: 32px;
	line-height: 32px;
	overflow: hidden;
	border-left: 1px solid #0066b3;
	font-size: 14px;
	color: #333;
	}
		.select_ul{position: absolute;
	z-index: 15;
	background: #fff;
	width: 100%;
	top: 29px;
	left: 0;
	display: none;
	max-height: 240px;
	overflow-y: auto;
	border: 1px solid #999;
	min-height: 70px;

	}
		.select_ul li{height: 30px;
	line-height: 30px;
	cursor: default;
	display: list-item;
	font-size: 14px;
	color: #333;

	}
	.select_delu{width: 73px;
	height: 32px;
	float: right;
	margin-top: 6px;
	margin-right: 20px;
	line-height: 31px;
	color: #fff;
	background:url(images/btn_login.png);
	text-indent: 30px;
	font-size: 14px;
	}
	
	.select_delu a{color: #FDFDFD}
	.select_ul .choose span{margin-left: -40px}
	.qurck_link_bottun{width: 270px;height: 17px;display: block;position: relative;}
	.qurck_link_bottun:hover .qurck_link_box{display: block;}
	.qurck_link_box{display: none;background: #eeeeee;margin-left: 2px;border-radius: 4px;position: absolute;width: 270px}
	.qurck_link_box_t{height: 24px;padding: 0 16px 0;line-height: 24px;background: #FFFFFF;}
	.qurck_link_box_t a{font-size: 12px;color: #333;padding: 2px}
	.qurck_link_box_b{height: 30px;line-height: 30px;background: url(images/top_info.png)no-repeat;;margin-left: 10px}
	.qurck_link_box_b_page{float: left;line-height: 30px;margin-left: 20px; margin-top:-5px}
	.qurck_link_box_b_page a{font-size: 12px;color: #1773B9;margin-right: 30px}
	
	.banner{
		
			width: 100%;
		    height: 300px;
			/*background: black;*/
			/*子绝父相*/
			position: relative;
			/*超出部分全部隐藏，解决横向滚动条*/
			overflow: hidden;
		}
	
		.banner ul{
			position: absolute;
		}
		.banner ul li{
			/*这个100%是相对于父盒子的（会把父盒子的宽度继承过来,如父盒子300%,这这里的100%就会相当于300%）*/
			width: 100%;
			height: 350px;
			float: left;
			background:  no-repeat center center;
		}
		/*.banner ul li:nth-child(1){*/
			/*background: url('./1.jpg') no-repeat center center;*/
		/*}*/
		/*.banner ul li:nth-child(2){*/
			/*background: url('./2.jpg') no-repeat center center;*/
		/*}*/
		/*.banner ul li:nth-child(3){*/
			/*background: url('./3.jpg') no-repeat center center;*/
		/*}*/
		.banner ol{
			/*width: 60px;*/
			height: 20px;
			background: rgba(0,0,0,0.5);
			position: absolute;
			left:50%;
			/*margin-left: -40px;*/
			bottom: 100px;
			padding: 0 10px;
			border-radius: 10px;
		}
		.banner ol li{
			width: 10px;
			height: 10px;
			float: left;
			margin: 5px 5px;
			background: rgba(255,255,255,0.5);
			border-radius: 50%;
			cursor: pointer;
		}
		.banner ol .current{
			background: rgba(255,255,255,1);
		}
		.banner i{
			width: 58px;
			height: 120px;
			position: absolute;
			top: 50%;
			margin-top: -120px;
			cursor: pointer;
			border-radius: 5px;
			display: none;
		}
		.banner .left{
			left: 60px;
			background: url('img/left_right.png') no-repeat 0 0px;
		}
		.banner .right{
			right: 60px;
			background: url('img/left_right.png') no-repeat 0px -120px;
		}
		.banner .left:hover , .banner .right:hover{
			background-color: rgba(0, 0, 0, 0.31);
		}
	
	
	
	
	</style>
</head>	

<body style="overflow-x: hidden">
<div class="header_top_box">
	<div class="header_top_main auto">
		<div class="header_top_left">
			<ul>
				<li class="se">
					<a href="#">个人客户</a>
				</li>
				<li>
					<a href="#">私人银行</a>
				</li>
				<li>
					<a href="#">公司机构</a>
				</li>
				<li>
					<a href="#">微小企业</a>
				</li>
				
			  <li class="business_box">
					<div class="business">
						<span><img src="images/sr_icon.png" width="79" height="23" alt=""/></span>
						<div class="business_text">
							<a href="#">个人商城</a><a href="#">企业商城</a>
						</div>
				  </div>
			  </li>
			  <div class="clear"></div>
			</ul>
		</div>
		<div class="header_top_right">
			<ul class="sq">
			<li><a href="#">网点及ATM</a></li>
			<li><a href="#">国内分行</a></li>
			<li><a href="#">建行集团</a></li>
			<li>
					<a href="#">在线客服</a><span>|</span>
			  </li>
				<li>
					客服热线：95533
				</li>
				<div class="clear"></div>
			</ul>
		</div>
	</div>
</div>
<div class="xuant" style="z-index: 77">
	<ul>
		<li id="xuant_2" class="xuant_q">
		<div class="xuant_w">
			<a href="#"><img src="images/y1.png" width="20" height="20" alt=""/></a>
		</div>
		<div class="text">
			<a href="#">我的.com</a>
		</div>
		</li>
		<li class="xuant_q">
		<div class="xuant_w">
			<a href="#"><img src="images/y3.png" width="22" height="21" alt=""/></a>
		</div>
		<div class="text">
			<a href="#">优惠直通</a>
		</div>
		</li>
		<li class="xuant_q">
		<div class="xuant_w">
			<a href="#"><img src="images/y_55.png" width="20" height="20" alt=""/></a>
		</div>
		<div class="text"><a href="#">分行推荐</a>
		</div>
		</li>
			</li>
		<li id="xuant_3" class="xuant_q">
		<div class="xuant_w">
			<a href="#"><img src="images/y4.png" width="20" height="20" alt=""/></a>
		</div>
		<div class="text">
			<a href="#">快速帮助</a>
		</div>
		</li>
	</ul>

</div>
<div class="header_box auto">
	<div class="header auto">
	<div class="qurck_link">
	<div class="select">
		<span class="select_value">个人网上银行</span>
		<div class="select_ul">
			<ul>
				<li class="choose">
					<span>个人网上平台</span>
				</li>
				<li class="choose">
					<span>个人网上平台</span>
				</li>
				<li class="choose">
					<span>个人网上平台</span>
				</li>
			</ul>
		</div>
	</div>
	<div class="select_delu">
	<a href="#">登录</a>
	</div>
	<div class="clear"></div>
	<div class="qurck_link_bottun">
	<div class="qurck_link_box">
		<div class="qurck_link_box_t">
			<a href="#">安全指引</a>
			<a href="#">安全指引</a>
			<a href="#">安全指引</a>
			<a href="#">安全指引</a>
		</div>
		<div class="qurck_link_box_b" style="z-index: 11">
			<ul>
				<li  class="qurck_link_box_b_page">
					<a href="#">进入我的icom</a>
				</li>
				<li class="qurck_link_box_b_page">
					<a href="#">善融商务</a>
				</li>
			</ul>
		</div>
	</div>
</div>
</div>
	
		<div class="loge">
			<a href="#"><img src="images/20151201084052927594.png" width="200" height="40" alt=""/></a>
		</div>
		<div class="sch">
			
		</div>
		<div class="nav"> 
		<ul>
		  <li class="nav_text">
				<a href="#">信用卡</a>
            <div class="xiala auto"style="z-index: 88">
<div class="xiala_top">
	<div class="xiala_left">
		<a href="#">信用卡></a>
	</div>
	
	<div class="xiala_main">
	
		<div class="main_top">
			<ul>
				<li class="main_title">
					<a href="#"><img src="images/m1.png" width="22" height="18" alt=""/></a>
					<span>业务办理</span>
				</li>
				<li class="main_title">
					<a href="#"><img src="images/m2.png" width="20" height="16" alt=""/></a>
					<span>人气产品</span>
				</li>
				<li id="main_title" class="main_title">
					<a href="#"><img src="images/m3.png" width="22" height="20" alt=""/></a>
					<span>热门推荐</span>
				</li>
			</ul>
		</div>
		<div class="main_midder_2">
		<div class="main_midder">
			<ul>
				<li class="main_midder_li">
					<a href="#">信用卡办理</a>
				</li>
				<li class="main_midder_li">
					<a href="#">在线开卡</a>
				</li>
				<li class="main_midder_li">
					<a href="#">账单查询</a>
				</li>
				<li class="main_midder_li">
					<a href="#">额度管理</a>
				</li>
			</ul>
			
		</div>
		<div class="main_midder_1">
			<ul>
				<li class="main_midder_li">
					<a href="#">办卡进度查询</a>
				</li>
				<li class="main_midder_li">
					<a href="#">积分商城</a>
				</li>
				<li class="main_midder_li">
					<a href="#">分期理财</a>
				</li>
				<li class="main_midder_li">
					<a href="#">在线挂失</a>
				</li>
			</ul>
			
		</div>
		</div>
		<div class="main_midder_2">
		<div class="main_midder">
			<ul>
				<li class="main_midder_li">
					<a href="#">全球支付信用卡</a>
				</li>
				<li class="main_midder_li">
					<a href="#">欧洲旅行信用卡</a>
				</li>
				<li class="main_midder_li">
					<a href="#">日本旅行信用卡</a>
				</li>
				<li class="main_midder_li">
					<a href="#">信用卡办理</a>
				</li>
			</ul>
			
		</div>
		<div id="main_midder_1" class="main_midder_1">
			<ul>
				<li class="main_midder_li">
					<a href="#">龙卡热购卡</a>
				</li>
				<li class="main_midder_li">
					<a href="#">EMV信用卡</a>
				</li>
				<li class="main_midder_li">
					<a href="#">更多</a>
				</li>
				
			</ul>
			
		</div>
		</div>
		<div class="main_midder_2">
		<div class="main_midder_1">
			<ul>
				<li class="main_midder_li">
					<a href="#">信用卡办理</a>
				</li>
				<li class="main_midder_li">
					<a href="#">信用卡办理</a>
				</li>
				<li class="main_midder_li">
					<a href="#">信用卡办理</a>
				</li>
				<li class="main_midder_li">
					<a href="#">信用卡办理</a>
				</li>
			</ul>
			
		</div>
		</div>
	</div>
	<div class="main_right" style="margin: 25px 0 0 20px">
    <img src="images/5804_1_1495002436.jpg" width="180" height="260" alt=""/ > </div>
	<div class="clear"></div>
	</div>
	
	<div class="xiala_bottun" >
   <ul>
   	<li class="xiala_bottun_li">
   		<div class="xiala_page">
	    <img src="images/b1.png" width="12" height="14" alt=""/> <a href="#">信用卡章程</a> </div>
	    
   	</li>
   	<li class="xiala_bottun_li">
   		<div class="xiala_page">
	   <img src="images/b2.png" width="14" height="14" alt=""/> <a href="#">还款方式</a> </div>
	    
   	</li>
   	<li class="xiala_bottun_li">
   		<div class="xiala_page">
	    <img src="images/b3.png" width="14" height="14" alt=""/> <a href="#">常见问题</a> </div>
	    
   	</li>
   	<li class="xiala_bottun_li">
   		<div class="xiala_page">
	    <img src="images/b4.png" width="14" height="14" alt=""/> <a href="#">收费标准</a> </div>
	    
   	</li>
   	<div class="clear"></div>
   </ul>
    </div>
</div>
			</li>
		  <li class="nav_text">
				<a href="#">投资理财</a>
			<div class="xiala "style="z-index: 88">
<div class="xiala_top auto">
	<div class="xiala_left">
		<a href="#">信用卡></a>
	</div>
	
	<div class="xiala_main">
	
		<div class="main_top">
			<ul>
				<li class="main_title">
					<a href="#"><img src="images/m1.png" width="22" height="18" alt=""/></a>
					<span>业务办理</span>
				</li>
				<li class="main_title">
					<a href="#"><img src="images/m2.png" width="20" height="16" alt=""/></a>
					<span>人气产品</span>
				</li>
				<li id="main_title" class="main_title">
					<a href="#"><img src="images/m3.png" width="22" height="20" alt=""/></a>
					<span>热门推荐</span>
				</li>
			</ul>
		</div>
		<div class="main_midder_2">
		<div class="main_midder">
			<ul>
				<li class="main_midder_li">
					<a href="#">信用卡办理</a>
				</li>
				<li class="main_midder_li">
					<a href="#">在线开卡</a>
				</li>
				<li class="main_midder_li">
					<a href="#">账单查询</a>
				</li>
				<li class="main_midder_li">
					<a href="#">额度管理</a>
				</li>
			</ul>
			
		</div>
		<div class="main_midder_1">
			<ul>
				<li class="main_midder_li">
					<a href="#">办卡进度查询</a>
				</li>
				<li class="main_midder_li">
					<a href="#">积分商城</a>
				</li>
				<li class="main_midder_li">
					<a href="#">分期理财</a>
				</li>
				<li class="main_midder_li">
					<a href="#">在线挂失</a>
				</li>
			</ul>
			
		</div>
		</div>
		<div class="main_midder_2">
		<div class="main_midder">
			<ul>
				<li class="main_midder_li">
					<a href="#">全球支付信用卡</a>
				</li>
				<li class="main_midder_li">
					<a href="#">欧洲旅行信用卡</a>
				</li>
				<li class="main_midder_li">
					<a href="#">日本旅行信用卡</a>
				</li>
				<li class="main_midder_li">
					<a href="#">信用卡办理</a>
				</li>
			</ul>
			
		</div>
		<div id="main_midder_1" class="main_midder_1">
			<ul>
				<li class="main_midder_li">
					<a href="#">龙卡热购卡</a>
				</li>
				<li class="main_midder_li">
					<a href="#">EMV信用卡</a>
				</li>
				<li class="main_midder_li">
					<a href="#">更多</a>
				</li>
				
			</ul>
			
		</div>
		</div>
		<div class="main_midder_2">
		<div class="main_midder_1">
			<ul>
				<li class="main_midder_li">
					<a href="#">信用卡办理</a>
				</li>
				<li class="main_midder_li">
					<a href="#">信用卡办理</a>
				</li>
				<li class="main_midder_li">
					<a href="#">信用卡办理</a>
				</li>
				<li class="main_midder_li">
					<a href="#">信用卡办理</a>
				</li>
			</ul>
			
		</div>
		</div>
	</div>
	<div class="main_right" style="margin: 25px 0 0 20px">
    <img src="images/5804_1_1495002436.jpg" width="180" height="260" alt=""/ > </div>
	<div class="clear"></div>
	</div>
	
	<div class="xiala_bottun" >
   <ul>
   	<li class="xiala_bottun_li">
   		<div class="xiala_page">
	    <img src="images/b1.png" width="12" height="14" alt=""/> <a href="#">信用卡章程</a> </div>
	    
   	</li>
   	<li class="xiala_bottun_li">
   		<div class="xiala_page">
	   <img src="images/b2.png" width="14" height="14" alt=""/> <a href="#">还款方式</a> </div>
	    
   	</li>
   	<li class="xiala_bottun_li">
   		<div class="xiala_page">
	    <img src="images/b3.png" width="14" height="14" alt=""/> <a href="#">常见问题</a> </div>
	    
   	</li>
   	<li class="xiala_bottun_li">
   		<div class="xiala_page">
	    <img src="images/b4.png" width="14" height="14" alt=""/> <a href="#">收费标准</a> </div>
	    
   	</li>
   	<div class="clear"></div>
   </ul>
    </div>
</div>
			</li>
		  <li class="nav_text">
				<a href="#">存货及银行卡</a>
<div class="xiala " style="z-index: 88">
<div class="xiala_top">
	<div class="xiala_left">
		<a href="#">信用卡></a>
	</div>
	
	<div class="xiala_main">
	
		<div class="main_top">
			<ul>
				<li class="main_title">
					<a href="#"><img src="images/m1.png" width="22" height="18" alt=""/></a>
					<span>业务办理</span>
				</li>
				<li class="main_title">
					<a href="#"><img src="images/m2.png" width="20" height="16" alt=""/></a>
					<span>人气产品</span>
				</li>
				<li id="main_title" class="main_title">
					<a href="#"><img src="images/m3.png" width="22" height="20" alt=""/></a>
					<span>热门推荐</span>
				</li>
			</ul>
		</div>
		<div class="main_midder_2">
		<div class="main_midder">
			<ul>
				<li class="main_midder_li">
					<a href="#">信用卡办理</a>
				</li>
				<li class="main_midder_li">
					<a href="#">在线开卡</a>
				</li>
				<li class="main_midder_li">
					<a href="#">账单查询</a>
				</li>
				<li class="main_midder_li">
					<a href="#">额度管理</a>
				</li>
			</ul>
			
		</div>
		<div class="main_midder_1">
			<ul>
				<li class="main_midder_li">
					<a href="#">办卡进度查询</a>
				</li>
				<li class="main_midder_li">
					<a href="#">积分商城</a>
				</li>
				<li class="main_midder_li">
					<a href="#">分期理财</a>
				</li>
				<li class="main_midder_li">
					<a href="#">在线挂失</a>
				</li>
			</ul>
			
		</div>
		</div>
		<div class="main_midder_2">
		<div class="main_midder">
			<ul>
				<li class="main_midder_li">
					<a href="#">全球支付信用卡</a>
				</li>
				<li class="main_midder_li">
					<a href="#">欧洲旅行信用卡</a>
				</li>
				<li class="main_midder_li">
					<a href="#">日本旅行信用卡</a>
				</li>
				<li class="main_midder_li">
					<a href="#">信用卡办理</a>
				</li>
			</ul>
			
		</div>
		<div id="main_midder_1" class="main_midder_1">
			<ul>
				<li class="main_midder_li">
					<a href="#">龙卡热购卡</a>
				</li>
				<li class="main_midder_li">
					<a href="#">EMV信用卡</a>
				</li>
				<li class="main_midder_li">
					<a href="#">更多</a>
				</li>
				
			</ul>
			
		</div>
		</div>
		<div class="main_midder_2">
		<div class="main_midder_1">
			<ul>
				<li class="main_midder_li">
					<a href="#">信用卡办理</a>
				</li>
				<li class="main_midder_li">
					<a href="#">信用卡办理</a>
				</li>
				<li class="main_midder_li">
					<a href="#">信用卡办理</a>
				</li>
				<li class="main_midder_li">
					<a href="#">信用卡办理</a>
				</li>
			</ul>
			
		</div>
		</div>
	</div>
	<div class="main_right" style="margin: 25px 0 0 20px">
    <img src="images/5804_1_1495002436.jpg" width="180" height="260" alt=""/ > </div>
	<div class="clear"></div>
	</div>
	
	<div class="xiala_bottun" >
   <ul>
   	<li class="xiala_bottun_li">
   		<div class="xiala_page">
	    <img src="images/b1.png" width="12" height="14" alt=""/> <a href="#">信用卡章程</a> </div>
	    
   	</li>
   	<li class="xiala_bottun_li">
   		<div class="xiala_page">
	   <img src="images/b2.png" width="14" height="14" alt=""/> <a href="#">还款方式</a> </div>
	    
   	</li>
   	<li class="xiala_bottun_li">
   		<div class="xiala_page">
	    <img src="images/b3.png" width="14" height="14" alt=""/> <a href="#">常见问题</a> </div>
	    
   	</li>
   	<li class="xiala_bottun_li">
   		<div class="xiala_page">
	    <img src="images/b4.png" width="14" height="14" alt=""/> <a href="#">收费标准</a> </div>
	    
   	</li>
   	<div class="clear"></div>
   </ul>
    </div>
</div>
			</li>
		  <li class="nav_text">
				<a href="#">电子银行</a>
			</li>
		  <li class="nav_text">
				<a href="#">悦享生活</a>
			</li>
		  <li class="nav_text">
				<a href="#">优质规划</a>
			</li>
			<div class="clear"></div>
		</ul>
	  </div>
	<a href="#"><div class="sch_2">
		
	</div>
	</a>
	<div class="clear"></div>
  </div>
</div>


<div class="banner">
	<ul></ul>
	<ol></ol>
	<i class="left"></i><i class="right"></i>
</div>

<script src="js/jquery-1.11.0.min.js" type="text/javascript"></script>
<script type="text/javascript">
	$(function(){ //页面加载完毕才执行

		//=========设置参数==========
		//图片统一高度：
		var images_height = '560px';
		//图片路径/链接(数组形式):
		var images_url = [
			'images/8429_1_1493883015.jpg',
			'images/8949_1_1501059757.jpg',
			'images/mainEcp.jpg'
		];
		var images_count = images_url.length;
		//console.log(images_count);

		//创建节点
		//图片列表节点
		for(var j=0;j<images_count+1;j++){
			$('.banner ul').append('<li></li>')
		}
		//轮播圆点按钮节点
		for(var j=0;j<images_count;j++){
			if(j==0){
				$('.banner ol').append('<li class="current"></li>')
			}else{
				$('.banner ol').append('<li></li>')
			}
		}

		//载入图片
		$('.banner ul li').css('background-image','url('+images_url[0]+')');
		$.each(images_url,function(key,value){
			$('.banner ul li').eq(key).css('background-image','url('+value+')');
		});

		$('.banner').css('height',images_height);

		$('.banner ul').css('width',(images_count+1)*100+'%');

		$('.banner ol').css('width',images_count*20+'px');
		$('.banner ol').css('margin-left',-images_count*20*0.5-10+'px');

		//=========================

		var num = 0;
		//获取窗口宽度
		var window_width = $(window).width();
		$(window).resize(function(){
			window_width = $(window).width();
			$('.banner ul li').css({width:window_width});
			clearInterval(timer);
			nextPlay();
			timer = setInterval(nextPlay,2000);
		});
		//console.log(window_width);
		$('.banner ul li').width(window_width);
		//轮播圆点
		$('.banner ol li').mouseover(function(){//用hover的话会有两个事件(鼠标进入和离开)
			$(this).addClass('current').siblings().removeClass('current');
			//第一张图： 0 * window_width
			//第二张图： 1 * window_width
			//第三张图： 2 * window_width
			//获取当前编号
			var i = $(this).index();
			//console.log(i);
			$('.banner ul').stop().animate({left:-i*window_width},500);
			num = i;
		});
		//自动播放
		var timer = null;
		function prevPlay(){
			num--;
			if(num<0){
				//悄悄把图片跳到最后一张图(复制页,与第一张图相同),然后做出图片播放动画，left参数是定位而不是移动的长度
				$('.banner ul').css({left:-window_width*images_count}).stop().animate({left:-window_width*(images_count-1)},500);
				num=images_count-1;
			}else{
				//console.log(num);
				$('.banner ul').stop().animate({left:-num*window_width},500);
			}
			if(num==images_count-1){
				$('.banner ol li').eq(images_count-1).addClass('current').siblings().removeClass('current');
			}else{
				$('.banner ol li').eq(num).addClass('current').siblings().removeClass('current');

			}
		}
		function nextPlay(){
			num++;
			if(num>images_count){
				//播放到最后一张(复制页)后,悄悄地把图片跳到第一张,因为和第一张相同,所以难以发觉,
				$('.banner ul').css({left:0}).stop().animate({left:-window_width},500);
				//css({left:0})是直接悄悄改变位置，animate({left:-window_width},500)是做出移动动画
				//随后要把指针指向第二张图片,表示已经播放至第二张了。
				num=1;
			}else{
				//在最后面加入一张和第一张相同的图片，如果播放到最后一张，继续往下播，悄悄回到第一张(肉眼看不见)，从第一张播放到第二张
				//console.log(num);
				$('.banner ul').stop().animate({left:-num*window_width},500);
			}
			if(num==images_count){
				$('.banner ol li').eq(0).addClass('current').siblings().removeClass('current');
			}else{
				$('.banner ol li').eq(num).addClass('current').siblings().removeClass('current');

			}
		}
		timer = setInterval(nextPlay,2000);
		//鼠标经过banner，停止定时器,离开则继续播放
		$('.banner').mouseenter(function(){
			clearInterval(timer);
			//左右箭头显示(淡入)
			$('.banner i').fadeIn();
		}).mouseleave(function(){
			timer = setInterval(nextPlay,2000);
			//左右箭头隐藏(淡出)
			$('.banner i').fadeOut();
		});
		//播放下一张
		$('.banner .right').click(function(){
			nextPlay();
		});
		//返回上一张
		$('.banner .left').click(function(){
			prevPlay();
		});
	});
</script>

 
<div class="index_scorll auto">
	<div class="index_scorll_left">
		<a href="#"><img src="images/btn_left.png" width="21" height="27" alt=""/></a>
	</div>
	<div class="index_scorll_right">
		<a href="#"><img src="images/btn_right.png" width="21" height="27" alt=""/></a>
	</div>
	<div class="index_scorll_box">
	<div class="index_scorll_main">
		<ul>
			<li class="index_scorll_li">
				<div class="index_scorll_top">
			   <div class="page"> <img src="images/20151210112849011770.png" width="55" height="55" alt=""/> </div>
				<div class="index_scorll_top_text"><a class="h2">账户查询</a><br>
				<a href="#">快速查询各类账户信息</a>
				</div>
				<div class="clear"></div>
			</div>
			<div class="index_scorll_botton">
				<a href="#">马上查询</a>
			</div>
			
			</li>
			<li class="index_scorll_li">
				<div class="index_scorll_top">
			   <div class="page"><img src="images/20160327025818381290.png" width="55" height="55" alt=""/> </div>
				<div class="index_scorll_top_text"><a class="h2">悦生活</a><br>
				<a href="#">生活缴费充值 信用卡</a>
				</div>
				<div class="clear"></div>
			</div>
			<div class="index_scorll_botton">
				<a href="#">马上办理</a>
			</div>
			
			</li>
			<li class="index_scorll_li">
				<div class="index_scorll_top">
			   <div class="page"> <img src="images/20151210152046089269.png" width="55" height="55" alt=""/></div>
				<div class="index_scorll_top_text"><a class="h2">业务申请</a><br>
				<a href="#">信用卡、贷款快速申请</a>
				</div>
				<div class="clear"></div>
			</div>
			<div class="index_scorll_botton">
				<a href="#">马上申请</a>
			</div>
			
			</li>
			<li class="index_scorll_li">
				<div class="index_scorll_top">
			   <div class="page"><img src="images/20160311111946099975.gif" width="55" height="55" alt=""/></div>
				<div class="index_scorll_top_text"><a class="h2">网点业务预约</a><br>
				<a href="#">在线填单取号 网点办理</a>
				</div>
				<div class="clear"></div>
			</div>
			<div class="index_scorll_botton">
				<a href="#">马上预约</a>
			</div>
			
			</li>
			
		</ul>
	</div>
	<div class="clear"></div>
	</div>
</div>
<div class="banner_q auto">

	<div class="banner_text">
		<span>快易金融</span>
	</div>
	<div class="banner_w">
	  <img src="images/index_title_box.gif" width="319" height="53" alt=""/>
	  <div class="banner_w_text"_text>
	  <span>集成资讯 产品 工具 服务，轻松选择 便捷交易</span>
</div>
</div>
<div class="clear"></div>
</div>
<div class="body_box">
	
	<div class="body_box_top auto">
	       <ul>
		    <li class="body_box_top_text"><a href="#">信用卡</a></li>
			<li class="body_box_top_text"><a href="#">投资理财</a></li>
			<li class="body_box_top_text"><a href="#">个人货代</a></li>
			<li class="body_box_top_text"><a href="#">电子银行</a></li>
	  </ul>
  </div>
		<div class="clear"></div>
</div>
<div class="body_index">
		<div class="body_index_main auto">
			<div class="main_left">
				<ul>
					<li class="main_left_1">
						<a href="#">理财产品></a>
						<p>综合账户管理</p>
						<p>专业金融服务</p>
					</li>
					<li class="main_left_1">
						<a href="#">理财产品></a>
						<p>综合账户管理</p>
						<p>专业金融服务</p>
					</li>
					<li class="main_left_1">
						<a href="#">理财产品></a>
						<p>综合账户管理</p>
						<p>专业金融服务</p>
					</li>
					<li class="main_left_1">
						<a href="#">理财产品></a>
						<p>综合账户管理</p>
						<p>专业金融服务</p>
					</li>
					
				</ul>
				<div class="clear"></div>
			</div>
			<div class="page_1">
	    <a href="#"><img src="images/20160324171414848479.jpg" width="360" height="380" alt=""/>
	    </a> 
	    <div class="clear"></div>
	    </div>
			<div class="main_letf_botton">
				<ul>
					<li class="main_image"><a href="#"><img src="images/6099_1_1500878894.jpg" width="280" height="210" alt=""/></a>
				    </li>
				    <li class="main_image"><a href="#"><img src="images/6099_1_1500878894.jpg" width="280" height="210" alt=""/></a>
				    </li>
				</ul>
			</div>
			<div class="clear"></div>
		</div>
</div>
<div class="main_line">
	<div class="main_line_q auto">
		<ul>
			<li class="main_line_w">
				<a href="#"><img src="images/20151206111925247226.png" width="93" height="64" alt=""/></a>
			</li>
			<li class="main_line_w">
				<a href="#"><img src="images/20160104160304803165.png" width="70" height="70" alt=""/></a>
			
			</li>
			<li class="main_line_w">
				<a href="#">购买理财产品有哪几个步骤？</a>
			</li>
			<li class="main_line_w">
				<a href="#"><img src="images/20160104160324221343.png" width="70" height="70" alt=""/></a>
			</li>
			<li class="main_line_w">
				<a href="#">如何为家庭选择保险产品？</a>
			</li>
			<li class="main_line_w">
				<a href="#"><img src="images/20160104160344930814.png" width="70" height="70" alt=""/></a>
			</li>
			<li class="main_line_w">
				<a href="#">如何在线购买基金？</a>
			</li>
			<div class="clear"></div>
		</ul>
		<div class="clear"></div>
	</div>
</div>
<div class="banner_q auto">
	<div class="banner_text">
		<span>悦享生活</span>
	</div>
	<div class="banner_w">
	  <img src="images/index_title_box.gif" width="319" height="53" alt=""/>
	  <div class="banner_w_text"_text>
	  <span>衣食住行 物有所值，在这里实现您的生活品质</span>
</div>
</div>
<div class="clear"></div>
</div>
<div class="body_main_middle auto">
	<div class="main_page_left">
		<a href="#"><img src="images/20160325100618720146.jpg" width="510" height="340" alt=""/></a>
	</div>
<div class="main_page_right">
  <ul class="botton">
			<li class="main_right_li">
				<a href="#"><img src="images/gyzx_01.png" width="51" height="56" alt=""/></a>
			</li>
			<li class="main_right_text">
				<a href="#">尚融商务></a>
				<p>网购新方式 正品保障 灵活支付 引领品质生活</p>
			</li>
    </ul>
		<ul>
			<li class="main_right_li">
				<a href="#"><img src="images/gyzx_02.png" width="51" height="57" alt=""/></a>
			</li>
			<li class="main_right_text">
				<a href="#">悦生活 ></a>
				<p>缴费服务覆盖全 吃喝玩乐优惠多 生活好帮手</p>
			</li>
		</ul>
	  <ul>
		  <li class="main_right_li">
			  <a href="#"><img src="images/gyzx_03.png" width="51" height="56" alt=""/></a>
	    </li>
		  <li class="main_right_text">
			  <a href="#">建行“房e通” ></a>
			  <p>现代生活 新购房主义 精品房源 全流程服务</p>
		  </li>
  </ul>
  </div>
	<div class="clear"></div>
</div>
<div class="main_line">
	<div class="main_line_q auto">
		<ul>
			<li id="main_line_w" class="main_line_w">
				<a href="#"><img src="images/zhs.png" width="92" height="63" alt=""/></a>
			</li>
			<li class="main_line_w">
				<a href="#"><img src="images/6173_1_1479089515.png" width="110" height="110" alt=""/></a>
			
			</li>
			<li class="main_line_w">
			<div class="main_line_w_text">
				<a href="#">今日团购<br>团精品</a><br>
				<span>够实惠</span>
			  </div>
			</li>
			<li class="main_line_w">
				<a href="#"><img src="images/8920_1_1500965629.png" width="110" height="110" alt=""/></a>
			</li>
			<li class="main_line_w">
				<div class="main_line_w_text">
				<a href="#">大牌分期购<br>游戏狂欢</a><br>
				<span>分期无忧</span>
				</div>
			</li>
			<li class="main_line_w">
				<a href="#"><img src="images/5809_2_1473227861.png" width="110" height="110" alt=""/></a>
			</li>
			<li class="main_line_w">
				<div class="main_line_w_text">
				<a href="#">话费打折<br>极速到账</a><br>
				<span>多方报价 给你最优</span>
				</div>
				
		  </li>
		</ul>
		<div class="clear"></div>
  </div>
</div>
<div class="banner_q auto">

	<div class="banner_text">
		<span>优质规划</span>
	</div>
	<div class="banner_w">
	  <img src="images/index_title_box.gif" width="319" height="53" alt=""/>
	  <div class="banner_w_text"_text>
	  <span>助力人生 规划未来，为您提供综合财务建议</span>
</div>
</div>
<div class="clear"></div>
</div>
<div class="body_main_footer auto">
	<ul>
		<li id="footer_li" class="footer_li">
			<div class="main_footer_top"><h1 style="color: #333;font-weight: normal">闲钱也能增值</h1></div>
			<div class="main_footer_midder"><span>钱不能“闲”，短打理收益高，<br>“巧”能生财，两千活出两万范</span></div>
			<div class="main_footer_btn">
				<a href="#">查看详情</a>
			</div>
		</li>
		<li class="footer_li">
	    <img src="images/20160325094259957202.jpg" width="260" height="320" alt=""/> 
	    </li>
	    <li class="footer_li">
        <img src="images/20160325094309401144.jpg" width="260" height="320" alt=""/> </li>
        <li id="footer_li" class="footer_li">
			<div class="main_footer_top"><h1 style="color: #333;font-weight: normal">闲钱也能增值</h1></div>
			<div class="main_footer_midder"><span>钱不能“闲”，短打理收益高，<br>“巧”能生财，两千活出两万范</span></div>
			<div class="main_footer_btn">
				<a href="#">查看详情</a>
			</div>
		</li>
		<div class="clear"></div>
	</ul>
</div>
<div class="main_old auto">
	<div class="old_top">
		<a href="#">“心”服务 新体验</a>
	</div>
		<div class="index_scorll_left_1">
		<a href="#"><img src="images/btn_left.png" width="21" height="27" alt=""/></a>
	</div>
	<div class="index_scorll_right_1">
		<a href="#"><img src="images/btn_right.png" width="21" height="27" alt=""/></a>
	</div>
	<div class="old_text auto">
		<a href="#">理财频道全新改版啦！</a><br>
		<span>支持在线购买理财产品，打理财富，规划人生，新版理财频道给您不一样的体验！ </span>
	</div>
	<div class="clear"></div>
</div>
<div class="footer_bottun auto">
	<div class="footer_bottun_top auto">
		<div class="f_top">
			<a href="#" style="font-size: 18px;line-height: 80px">最近公告></a>
		</div>
		<ul>
			<li class="footer_bottun_li">
			<div class="date">
				<div class="big_day">27</div>
				<div class="short_mot">06月</div>
			</div>
			<div class="top">
			<div class="footer_text_top" style="width: 250px;">
				<a href="#">关于实施《非居民金融账户涉税信息尽...</a>
			</div>
			<div class="footer_text_bottun" style="width: 250px;">
				<span>尊敬的客户：为了履行金融账户涉税信息自动交换国际义务，规范金融机构对非居民金融账户涉税信息尽职调查行为，</span>
			</div>
			</div>
			</li>
			<li class="footer_bottun_li">
			<div class="date">
				<div class="big_day">27</div>
				<div class="short_mot">06月</div>
			</div>
			<div class="top">
			<div class="footer_text_top" style="width: 250px;">
				<a href="#">关于实施《非居民金融账户涉税信息尽...</a>
			</div>
			<div class="footer_text_bottun" style="width: 250px;">
				<span>尊敬的客户：为了履行金融账户涉税信息自动交换国际义务，规范金融机构对非居民金融账户涉税信息尽职调查行为，</span>
			</div>
			</div>
			</li>
			<li class="footer_bottun_li">
			<div class="date">
				<div class="big_day">27</div>
				<div class="short_mot">06月</div>
			</div>
			<div class="top">
			<div class="footer_text_top" style="width: 250px;">
				<a href="#">关于实施《非居民金融账户涉税信息尽...</a>
			</div>
			<div class="footer_text_bottun" style="width: 250px;">
				<span>尊敬的客户：为了履行金融账户涉税信息自动交换国际义务，规范金融机构对非居民金融账户涉税信息尽职调查行为，</span>
			</div>
			</div>
			</li>
			<div class="clear"></div>
		</ul>
	</div>
</div>
<div class="footer_down">
	<div class="footer_down_top auto">
	<ul>
	<li>
		<a href="#"><img src="images/footer_links_img_new.gif" width="94" height="34" alt=""/></a>
	  </li>
		<li id="li">
			<a href="#"> 服务价目表</a>
		</li>
		<li id="li">
			<a href="#"> 服务价目表</a>
		</li>
		<li id="li">
			<a href="#"> 服务价目表</a>
		</li>
		<li id="li">
			<a href="#"> 服务价目表</a>
		</li>
		<li id="li">
			<a href="#"> 服务价目表</a>
		</li>
		<li id="li">
			<a href="#"> 服务价目表</a>
		</li>
	  </ul>
		<div class="footer_down_right">
			<a href="#">繁体</a><a>/<a/><a href="#">ENGLISH</a>
		</div>
		<div class="clear"></div>
	</div>
</div>
<div class="footer_bottun_2">
<div class="footer_down_bottun auto">
		<div class="down_page">
	    <img src="images/copy_right_img.gif" width="22" height="28" alt=""/> </div>
	<div class="down_text">
			
<span>© 版权所有中国建设银行</span> <span>京ICP备13030780号 京公网安备：110102000450</span><br>
<span>总行地址：中国北京西城区金融大街25号</span> <span>邮编：100033 手机网站：m.ccb.com</span>

	</div>
		<ul>
			<li class="down_page2">
		    <img src="images/wb.382411751461452652833.jpg" width="57" height="57" alt=""/> </li>
		    <li class="down_page2"><img src="images/weixin.382411751461452652852.jpg" width="57" height="57" alt=""/></li>
		    <li class="down_page2">
    	    <img src="images/sj.jpg" width="57" height="57" alt=""/> </li>
		</ul>
	
  </div>
</div>
	
</body>
</html>
