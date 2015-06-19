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
               <latitude>43.35012</latitude>
               <longitude>10.52148</longitude>
               <startTime>2015-01-01T00:00:00</startTime>
               <endTime>2015-02-28T00:00:00</endTime>
               <weatherVariable>0 0 0</weatherVariable>
            </WeatherScenarioSimpleRequestMessage>
         </payload>
      </capabilities>
   </WeatherData>
   <PestModel>
      <lowerThreshold>12</lowerThreshold>
      <upperThreshold>32</upperThreshold>
      <requiredDayDegree>100</requiredDayDegree>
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
        <lowerThreshold>12</lowerThreshold>
        <upperThreshold>32</upperThreshold>
        <requiredDayDegree>100</requiredDayDegree>
        <values>
            <ModelResult>
                <ok>1</ok>
                <day_degree>0.2</day_degree>
                <events>
                    <item0>
                        <label>Completed Date</label>
                        <value/>
                    </item0>
                </events>
                <results>
                    <headers>Cumulated;Percentage</headers>
                    <values>36270</values>
                </results>
                <message>The model has been runned successully!</message>
            </ModelResult>
        </values>
    </PestModel>
</RunPestModelResponseMessage>
```