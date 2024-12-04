# Unreal Insights

#### ✔️ Unreal Insights를 통한 원인 추적 및 분석
<img src="https://github.com/user-attachments/assets/24df9acd-3595-49b0-9572-458395c95c68" width="400" height="400" />

* 10만개의 데이터를 N개의 Batch만큼 나누어 보냈을 때, AddItem()과 SetListItems()의 성능 비교 분석

#### ✔️ 분석 결과
* 총 처리 시간
<img src="https://github.com/user-attachments/assets/2acd7434-bb7c-43c8-8754-f3a1855b2208" width="400" height="400" />
<html xmlns:m="http://schemas.microsoft.com/office/2004/12/omml"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=PowerPoint.Slide>
<meta name=Generator content="Microsoft PowerPoint 15">
<!--tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
td
	{padding-top:1.0px;
	padding-right:1.0px;
	padding-left:1.0px;
	mso-ignore:padding;
	color:windowtext;
	font-size:18.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Arial;
	mso-generic-font-family:auto;
	mso-font-charset:0;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;}
.oa1
	{border-top:1.0pt solid white;
	border-right:1.0pt solid white;
	border-bottom:3.0pt solid white;
	border-left:1.0pt solid white;
	background:black;
	mso-pattern:auto none;
	text-align:center;
	vertical-align:middle;
	padding-bottom:3.6pt;
	padding-left:7.2pt;
	padding-top:3.6pt;
	padding-right:7.2pt;}
.oa2
	{border-top:3.0pt solid white;
	border-right:1.0pt solid white;
	border-bottom:1.0pt solid white;
	border-left:1.0pt solid white;
	background:#CBCBCB;
	mso-pattern:auto none;
	text-align:center;
	vertical-align:middle;
	padding-bottom:3.6pt;
	padding-left:7.2pt;
	padding-top:3.6pt;
	padding-right:7.2pt;}
.oa3
	{border:1.0pt solid white;
	background:#E7E7E7;
	mso-pattern:auto none;
	text-align:center;
	vertical-align:middle;
	padding-bottom:3.6pt;
	padding-left:7.2pt;
	padding-top:3.6pt;
	padding-right:7.2pt;}
.oa4
	{border:1.0pt solid white;
	background:#CBCBCB;
	mso-pattern:auto none;
	text-align:center;
	vertical-align:middle;
	padding-bottom:3.6pt;
	padding-left:7.2pt;
	padding-top:3.6pt;
	padding-right:7.2pt;}
-->
</head>

<body>
<!--StartFragment-->


N | AddItems | SetListItems | 개선율 (%)
-- | -- | -- | --
100 | 9.42   s | - | -
300 | 5.59   s | 2.97   s | 46.8
500 | 4.86   s | - | -
1000 | 4.30   s | 0.99   s | 76.9
10000 | 3.79   s | 0.23   s | 93.9



<!--EndFragment-->
</body>

</html>

-> SetListItems 방식이 대량 데이터를 처리할 때 성능 개선 폭이 극대화됨

* 최저 FPS
<img src="https://github.com/user-attachments/assets/b699ea63-6897-4585-b59d-d4404398a0c9" width="400" height="400" />
<html xmlns:m="http://schemas.microsoft.com/office/2004/12/omml"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=PowerPoint.Slide>
<meta name=Generator content="Microsoft PowerPoint 15">
<!--tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
td
	{padding-top:1.0px;
	padding-right:1.0px;
	padding-left:1.0px;
	mso-ignore:padding;
	color:windowtext;
	font-size:18.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Arial;
	mso-generic-font-family:auto;
	mso-font-charset:0;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;}
.oa1
	{border-top:1.0pt solid white;
	border-right:1.0pt solid white;
	border-bottom:3.0pt solid white;
	border-left:1.0pt solid white;
	background:black;
	mso-pattern:auto none;
	text-align:center;
	vertical-align:middle;
	padding-bottom:3.6pt;
	padding-left:7.2pt;
	padding-top:3.6pt;
	padding-right:7.2pt;}
.oa2
	{border-top:3.0pt solid white;
	border-right:1.0pt solid white;
	border-bottom:1.0pt solid white;
	border-left:1.0pt solid white;
	background:#CBCBCB;
	mso-pattern:auto none;
	text-align:center;
	vertical-align:middle;
	padding-bottom:3.6pt;
	padding-left:7.2pt;
	padding-top:3.6pt;
	padding-right:7.2pt;}
.oa3
	{border:1.0pt solid white;
	background:#E7E7E7;
	mso-pattern:auto none;
	text-align:center;
	vertical-align:middle;
	padding-bottom:3.6pt;
	padding-left:7.2pt;
	padding-top:3.6pt;
	padding-right:7.2pt;}
.oa4
	{border:1.0pt solid white;
	background:#CBCBCB;
	mso-pattern:auto none;
	text-align:center;
	vertical-align:middle;
	padding-bottom:3.6pt;
	padding-left:7.2pt;
	padding-top:3.6pt;
	padding-right:7.2pt;}
-->
</head>

<body>
<!--StartFragment-->


N | AddItems | SetListItems | 개선율 (%)
-- | -- | -- | --
100 | 66.1   fps | - | -
300 | 36.7   fps | 89.6   fps | 144.1
500 | 23.9   fps | - | -
1000 | 13.2   fps | 94.2   fps | 613.6
10000 | 1.5   fps | 106.5   fps | 7010.0



<!--EndFragment-->
</body>

</html>

-> 데이터가 많아질수록 급격히 저하되는 AddItems 방식에 비해 SetListItems 는 안정적으로 유지

* 한 프레임에서 걸린 최대 시간
<img src="https://github.com/user-attachments/assets/08127505-1188-4c5d-8195-7f8c90d98601" width="400" height="400" />
<html xmlns:m="http://schemas.microsoft.com/office/2004/12/omml"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=PowerPoint.Slide>
<meta name=Generator content="Microsoft PowerPoint 15">
<!--tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
td
	{padding-top:1.0px;
	padding-right:1.0px;
	padding-left:1.0px;
	mso-ignore:padding;
	color:windowtext;
	font-size:18.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Arial;
	mso-generic-font-family:auto;
	mso-font-charset:0;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;}
.oa1
	{border-top:1.0pt solid white;
	border-right:1.0pt solid white;
	border-bottom:3.0pt solid white;
	border-left:1.0pt solid white;
	background:black;
	mso-pattern:auto none;
	text-align:center;
	vertical-align:middle;
	padding-bottom:3.6pt;
	padding-left:7.2pt;
	padding-top:3.6pt;
	padding-right:7.2pt;}
.oa2
	{border-top:3.0pt solid white;
	border-right:1.0pt solid white;
	border-bottom:1.0pt solid white;
	border-left:1.0pt solid white;
	background:#CBCBCB;
	mso-pattern:auto none;
	text-align:center;
	vertical-align:middle;
	padding-bottom:3.6pt;
	padding-left:7.2pt;
	padding-top:3.6pt;
	padding-right:7.2pt;}
.oa3
	{border:1.0pt solid white;
	background:#E7E7E7;
	mso-pattern:auto none;
	text-align:center;
	vertical-align:middle;
	padding-bottom:3.6pt;
	padding-left:7.2pt;
	padding-top:3.6pt;
	padding-right:7.2pt;}
.oa4
	{border:1.0pt solid white;
	background:#CBCBCB;
	mso-pattern:auto none;
	text-align:center;
	vertical-align:middle;
	padding-bottom:3.6pt;
	padding-left:7.2pt;
	padding-top:3.6pt;
	padding-right:7.2pt;}
-->
</head>

<body>
<!--StartFragment-->


N | AddItems | SetListItems | 개선율 (%)
-- | -- | -- | --
100 | 15.12   ms | - | -
300 | 27.22   ms | 11.16   ms | 59.0
500 | 41.92   ms | - | -
1000 | 75.52   ms | 10.61   ms | 85.9
10000 | 672.96   ms | 9.39   ms | 98.6



<!--EndFragment-->
</body>

</html>

-> SetListItems 는 한 프레임에서 걸린 최대 시간이 데이터의 수와 상관없이 일정