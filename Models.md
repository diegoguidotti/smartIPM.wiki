
The runModel API require two type of data:
* some weather data (temperatures)
* a model structure (defining how the temperature need to be summed)

The basic payload should be the folllowing one:

``` xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<nsipm:RunModelRequestMessage xmlns:ns2="http://www.limetri.eu/schemas/ygg" xmlns:ns3="http://www.fispace.eu/domain/ag" xmlns:nsipm="http://www.smartIPM.eu/schema"> 
	<nsipm:WeatherData>
		...
	<nsipm:WeatherData>
	<nsipm:PestModel>
		<lowerThreshold>10</lowerThreshold>
		<upperThreshold>32</upperThreshold>
		<requiredDayDegree>100</requiredDayDegree>
	</nsipm:PestModel>
</nsipm:RunModelRequestMessage>
```


