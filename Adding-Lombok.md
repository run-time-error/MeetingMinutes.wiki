[Lombok](https://projectlombok.org/) is used inorder to reduce the boilerplate code. Also it comes with a nice advantage of logging with different loggers. So it is useful to note down how to integrate this in the IDE. 

***
* First Update the Maven Project. It will install the necessary lombok jar. 
* Find the jar. In Windows it should in the C drive Users\{UserName}\.m2\projectlombok\lombok folder
* double click the jar.
* It will open up a installation wizard which will guide you through installation process in your respective java IDE.(Eclipse, NetBeans, IntelliJ)
* Restart the IDE if it was open previously.

You can check whether lombok was installed properly or not by writing a simple java class and annotate with @GETTER / @SETTER and you can see in the outline tab ( If you can not find outline tab go ahead click window > show view > outline in Eclipse) 
***
NetBeans and IntelliJ methods of getting outline will be added later.
***
If all things have been done properly you should see the getter/setter method in the outline tab which is not wriiten in the actual java class.