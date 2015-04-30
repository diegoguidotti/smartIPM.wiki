Welcome to the smartIPM wiki!

Test the FISPACE SDI step by step.

##Prerequisite
* create an user on the experimentation environment: http://37.131.251.117:8080/gui/fispace/auth/login
* send an email to fispace-user-mgmt@fispace.eu asking to be upgraded as developer and business integrator

## 1. Create/select a web service

We have created a web services to provide weather data using the _WeatherScenarioSimpleRequestMessage_ as an input obtaning a _WeatherScenarioSimpleResponseMessage_ as an output. At the moment you can use the messages define by the [AG XML schema](https://bitbucket.org/fispace/core/src/bc191edecc58a6eac57107681772f5108c797b12/api/src/main/resources/schema/domain/ag/AGMessages.xsd?at=default) 

The implemented API si available at the following address: http://www.smartipm.eu/smartIPM/api/weather-scenario-simple

You can test it using the following call:
```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<ns3:WeatherScenarioSimpleRequestMessage xmlns:ns2="http://www.limetri.eu/schemas/ygg" xmlns:ns3="http://www.fispace.eu/domain/ag"> 
     <latitude>43.76919</latitude>
     <longitude>10.38272</longitude>
     <startTime>2015-02-13T00:00:00</startTime>
     <endTime>2015-02-14T12:00:00</endTime> 
     <weatherVariable>0 0 0</weatherVariable>
     <weatherVariable>0 1 8</weatherVariable>
</ns3:WeatherScenarioSimpleRequestMessage>
```

##2 setup the FISpace environment

1. Login in FISPAce and visit the "Business & Capabilities" section (jigsaw tile icon) or visit:
http://37.131.251.117:8080/gui/fispace/options/businessCapabilities
2. create a new Capability Type. You need to assign a name, define request and reponse message, and define the schema. if your own message is not in [AG XML schema](https://bitbucket.org/fispace/core/src/bc191edecc58a6eac57107681772f5108c797b12/api/src/main/resources/schema/domain/ag/AGMessages.xsd?at=default) you need the FISpace guy to add it. Here's my own capability type:
```xml
    <capabilityType>
      <id>26</id>
       <name>smartIPMWeatherScenarioSimple</name>
       <requestMessageType>WeatherScenarioSimpleRequestMessage</requestMessageType>
      <responseMessageType>WeatherScenarioSimpleResponseMessage</responseMessageType>
      <schemaLocation>classpath:/schema/domain/ag/AGMessages.xsd</schemaLocation>
      <contextPath>eu.fispace.api.ag</contextPath>
     </capabilityType>`
```
3. Create a capability. You should choose a description of the capabilty, the URL of the web services and select from the capability types what you have previously defined.

Here's my type: 
 ```xml
 <capability>
  <id>18</id>
  <description>smartIPWeatherScenarioSimpleCapabilities</description>
  <uri>
    http://www.smartipm.eu/smartIPM/api/weather-scenario-simple
   </uri>
   <cte_id>26</cte_id>
 </capability>
 ```
You can check your capabilities at the following address: http://37.131.251.117:8080/sdi/api/capabilities

4.  Create Business Process Template

```xml

```


5.  Create Business Process

```xml
<businessProcess>
<id>8</id>
<name>smartIPMWeatherScenarioSimpleBusinessProcess</name>
<bpt_id>3</bpt_id>
<capabilities>
<id>18</id>
<description>smartIPWeatherScenarioSimpleCapabilities</description>
<uri>
http://www.smartipm.eu/smartIPM/api/weather-scenario-simple
</uri>
<cte_id>26</cte_id>
</capabilities>
</businessProcess>
```


## define a BBC Bridge

http://37.131.251.156:8080/CBBridge/

## define a BCM 

work in progress...

http://37.131.251.156:8080/CBBridge/

## ACSI setup 

work in progress...
http://37.131.251.156:8080/AcsiWeb/AcsiEditor.html  userID/password is fispaceUser/fispaceUser.


## (finally) call the SDI

http://37.131.251.117:8080/sdi/api/capabilities/smartIPMWeatherScenarioSimple/use 






