
The runModel API require two type of data:
* some weather data (temperatures)
* a model structure (defining how the temperature need to be summed)

The basic payload should be the following one:

``` xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<nsipm:RunPestModelRequestMessage xmlns:ns2="http://www.limetri.eu/schemas/ygg" xmlns:ns3="http://www.fispace.eu/domain/ag" xmlns:nsipm="http://www.smartIPM.eu/schema"> 
	<nsipm:WeatherData>
		...
	<nsipm:WeatherData>
	<nsipm:PestModel>
		<lowerThreshold>10</lowerThreshold>
		<upperThreshold>32</upperThreshold>
		<requiredDayDegree>100</requiredDayDegree>
	</nsipm:PestModel>
</nsipm:RunPestModelRequestMessage>
```

We have several options to define weather data:

1. TwoCalls: the client ask for weather data and then communicate the weather data to the runPestModel
2. SingleCall: The client communicate to the runPestModel the address of the weather provider getting back the results

##1. Make two calls

As a weather data source we can use the WeatherScenarioSimpleResponseMessage. The client will:

1. the client send a call to a WeatherScenarioSimple service sending a WeatherScenarioSimpleRequestMessage
2. the weatherProvider reply to the client the WeatherScenarioSimpleResponseMessage
3. the client send a call to a RunPestModel writing  the WeatherScenarioSimpleResponseMessage  in the RunPestModelRequestMessage
4. the runModel reply to the client a runPestModelResponseMessage

![two call schema](smartIPMRunModel1.png)

``` xml
<nsipm:WeatherData>
		<ns3:WeatherScenarioSimpleResponseMessage >
				<latitude>43.35012</latitude>
				<longitude>10.52148</longitude>
				<startTime>2015-01-01 00:00:00</startTime>
				<endTime>2015-01-02 00:00:00</endTime>
				<weatherVariable>0 0 0</weatherVariable>				
				<weatherVariable>0 0 4</weatherVariable>
				<weatherVariable>0 0 5</weatherVariable>
				<blockSeparator>:::</blockSeparator>
				<decimalSeparator>.</decimalSeparator>
				<tokenSeparator>;</tokenSeparator>
				<values>2015-01-01 00:00:00+01;4;0;-1.2;9.2:::2015-01-02 00:00:00+01;7.7;0;0.7;14.7:::</values>
		</ns3:WeatherScenarioSimpleResponseMessage>
	<nsipm:WeatherData>
```

##2. SingleCall

1. The client send a send a RunPestModelRequestMessage defining in the payload the URI of the weather provider and a  WeatherScenarioSimpleResponseMessage  
2. the runModel call a WeatherScenarioSimple service sending the WeatherScenarioSimpleResponseMessage
3. the weatherProvider send a WeatherScenarioSimpleResponseMessage to the runModel
3. the runModel send back to the client the RunPestModelResponseMessage

![two call schema](smartIPMRunModel2.png)

``` xml
<nsipm:WeatherData>
		<capabilities>
			<id>31</id>
			<description>smartipmslovenia</description>
			<uri>
				http://fispace.bo-mo.si:8080/weather-scenario-provider-backend/api/weather-scenario-simple/PROVIDE_WEATHER_SCENARIO_SIMPLE
			</uri>
			<cte_id>26</cte_id>
			<payload>
					<ns3:WeatherScenarioSimpleRequestMessage xmlns:ns2="http://www.limetri.eu/schemas/ygg" xmlns:ns3="http://www.fispace.eu/domain/ag"> 
				 		<latitude>43.76919</latitude>
				 		<longitude>10.38272</longitude>
				 		<startTime>2015-02-13T00:00:00</startTime>
				 		<endTime>2015-02-14T12:00:00</endTime> 
				 		<weatherVariable>0 0 0</weatherVariable>
				 		<weatherVariable>0 0 4</weatherVariable>
				 		<weatherVariable>0 0 5</weatherVariable>
				</ns3:WeatherScenarioSimpleRequestMessage>  
			</payload>
		</capabilities>		
	<nsipm:WeatherData>
```

##Use SDI

...

