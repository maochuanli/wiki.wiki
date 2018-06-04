https://kall.kiwiplan.co.nz/kall/kiwiplan/issueViewer.do?id=6071099

# Plant Performance Web
The jar file hard coded the plant code in the kp-plant-performance-web-8.10.jar file.

>
> /kiwi/services/web/kiwi_site/8.61.2082/webapps/kp-plant-performance-web/WEB-INF/lib/kp-plant-performance-web-8.61.2.jar

In the jar file, there is an XML file named "applicationContext.xml", for non-default plant code plant, we need update the jar file's xml file with the special plant code.

```
xlmain, GEN/PL

 1      Plant Number                   20000
 2      Plant Code                     20000
 3      Plant Name                     Cambridge
```

## Update the xml file as:

```xml
  <!-- Plant Performance Specific Services -->
  <bean id="plantPerformanceServiceFactory" class="kiwiplan.plantperformance.web.service.PlantPerformanceServiceFactory" />
  <bean id="plantPerformanceService" factory-bean="plantPerformanceServiceFactory" factory-method="getPlantPerformanceService" />
  <bean id="plantPerformanceDashboardDataAccess" class="kiwiplan.plantperformance.web.service.PlantPerformanceDataAccessImpl">
    <constructor-arg index="0" ref="dashboardDataProviderManager" />
    <constructor-arg index="1" ref="permissionManager"/>
    <constructor-arg index="2" ref="plantPerformanceService"/>
    <constructor-arg index="3" type="int" value="20000"/> <!--  Change 'value' to whatever plant to point to. -->
  </bean>
  
  <bean id="plantPerformanceWebService" class="kiwiplan.plantperformance.web.service.PlantPerformanceWebServiceImpl" depends-on="preferencesHandler" scope="session">
    <aop:scoped-proxy proxy-target-class="false"/>
    <constructor-arg index="0" ref="plantPerformanceService"/>
    <constructor-arg index="1" ref="preferencesManagerInstance"/>
    <constructor-arg index="2" type="int" value="20000"/> <!--  Change 'value' to whatever plant to point to. -->
    <dwr:remote javascript="PlantPerformanceService">
    </dwr:remote>
  </bean>

```
