This paragraph shows how to call the RunModel API developed for the smartIPM project and the relative response.

The API Url is:
http://www.smartipm.eu/smartIPM/api/run-model/

# RunModel
The request should be an xml like this one
```xml
<?xml version="1.0" encoding="UTF-8"?>
<RunPestModelRequestMessage xmlns:ns2="http://www.limetri.eu/schemas/ygg" xmlns:ns3="http://www.fispace.eu/domain/ag" xmlns:nsipm="http://www.smartIPM.eu/schema">
   <WeatherData>
      <capabilities>
         <id>31</id>
         <description>smartipmslovenia</description>
         <uri>http://www.smartipm.eu/smartIPM/api/weather-scenario-simple</uri>
         <cte_id>26</cte_id>
         <payload>
            <WeatherScenarioSimpleRequestMessage>
               <latitude>43.733398628766096</latitude>
               <longitude>10.512542724609375</longitude>
               <startTime>2014-07-01T00:00:00</startTime>
               <endTime>2014-12-31T00:00:00</endTime>
               <weatherVariable>0 0 0</weatherVariable>
            </WeatherScenarioSimpleRequestMessage>
         </payload>
      </capabilities>
   </WeatherData>
   <PestModel>
      <lowerThreshold>10</lowerThreshold>
      <upperThreshold>40</upperThreshold>
      <requiredDayDegree>369</requiredDayDegree>
   </PestModel>
</RunPestModelRequestMessage>
```

As response the system provide a new XML with the following format:
```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<RunPestModelResponseMessage 
    xmlns:ns2="http://www.limetri.eu/schemas/ygg" 
    xmlns:ns3="http://www.fispace.eu/domain/ag" 
    xmlns:nsipm="http://www.smartIPM.eu/schema">
    <WeatherData>
        <WeatherScenarioSimpleResponseMessage 
            xmlns:ns2="http://www.limetri.eu/schemas/ygg" 
            xmlns:ns3="http://www.fispace.eu/domain/ag">
            <latitude></latitude>
            <longitude></longitude>
            <startTime></startTime>
            <endTime></endTime>
        </WeatherScenarioSimpleResponseMessage>
    </WeatherData>
    <PestModel>
        <lowerThreshold>10</lowerThreshold>
        <upperThreshold>40</upperThreshold>
        <requiredDayDegree>369</requiredDayDegree>
        <values>
            <ModelResult>
                <ok>1</ok>
                <day_degree>782.9</day_degree>
                <events>
                    <item0>
                        <label>Completed Date</label>
                        <value>2014-08-20 00:00:00+02</value>
                    </item0>
                </events>
                <results>
                    <headers>Cumulated;Percentage</headers>
                    <values>370576</values>
                </results>
                <message>The model has been runned successully!</message>
            </ModelResult>
        </values>
    </PestModel>
</RunPestModelResponseMessage>
```