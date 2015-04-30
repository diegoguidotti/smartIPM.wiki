Welcome to the smartIPM wiki!

Test the FISPACE SDI step by step.

## 1. Create a web service on your server

We have created a web services to provide weather data using the _WeatherScenarioSimpleRequestMessage_ as an input obtaning a _WeatherScenarioSimpleResponseMessage_ as an output. At the moment you can use the messages define by the [AG XML schema](https://bitbucket.org/fispace/core/src/bc191edecc58a6eac57107681772f5108c797b12/api/src/main/resources/schema/domain/ag/AGMessages.xsd?at=default) 

The implemented API si available at the following address: http://www.smartipm.eu/smartIPM/api/weather-scenario-simple

You can test it isung the follwong call:

`<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<ns3:WeatherScenarioSimpleRequestMessage xmlns:ns2="http://www.limetri.eu/schemas/ygg" xmlns:ns3="http://www.fispace.eu/domain/ag"> 
 <latitude>43.76919</latitude>
 <longitude>10.38272</longitude>
 <startTime>2015-02-13T00:00:00</startTime>
 <endTime>2015-02-14T12:00:00</endTime> 
 <weatherVariable>0 0 0</weatherVariable>
 <weatherVariable>0 1 8</weatherVariable>
</ns3:WeatherScenarioSimpleRequestMessage>`