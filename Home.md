Welcome to the Customized-Charts wiki!

![](https://github.com/licongchao/Customized-Charts/blob/master/scanProgress.PNG)

sample scripts


`
<div id="arctest" style="width:300px;height:300px;"></div>

var scanProgressChartModule = new ScanProgressChartModule();
scanProgressChartModule
.container("arctest")
.init()
.initThreshold([50,80])
.render([49,80], false);

`

