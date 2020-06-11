Welcome to the Customized-Charts wiki!

sample scripts

`
<head>
</head>
<body>
<div id="arctest" style="width:300px;height:300px;"></div>
<div id="arctest2" style="width:400px;height:400px;"></div>
</body>

<script type="text/javascript" src="jquery-3.4.1.min.js"></script>
<script type="text/javascript" src="d3.min.js"></script>
<script type="text/javascript" src="scanProcess.js"></script>
<script>
var scanProgressChartModule = new ScanProgressChartModule();
scanProgressChartModule.container("arctest").init()
.initThreshold([50,80])
.render([49,80], false);

var scanProgressChartModule2 = new ScanProgressChartModule();
scanProgressChartModule2.container("arctest2").init()
.initThreshold([50,80])
.render([90,70], true);
</script>
</html>
`

