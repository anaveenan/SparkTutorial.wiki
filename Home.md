#####1) Creating a spark app using sbt
1. Start command line in terminal and create a directory for your project. Call the name of the project as lab1
2. Inside the new directory, run the sbt command
3. SBT console will show up. Enter the following commands     
     `name :="lab5"`    
     `version := "1.0"`    
     `scalaVersion := "2.10.4"`     
     `session save`    
     `exit`     
4. Once you exit you should have a basic build.sbt file along within the project directory 
5. Now create the following directory structure     
```
src/
 main/
  resources/
  scala/
 test/
  resources/
  scala/
```
6. create file lab1.scala under src/main/scala      
7. Copy the following sample app into lab1.scala     
```
package labs
import org.apache.spark.{SparkConf,SparkContext}

object Lab1 {
	def main (args: Array[String])={
		val sc=new SparkContext(new SparkConf().setAppName("labs"))
		val trips =sc.textFile("/Users/narjunan/Downloads/data/trips/trip_data.csv")
		val stations=sc.textFile("/Users/narjunan/Downloads/data/stations/station_data.csv")
		trips.count()
		stations.count()
		println("Press [Enter] to quit")
		Console.readLine()
		sc.stop()
	}
}
```
8. From root of lab1 directory, run:
```
sbt compile
```
9. Verify no error occurred. If any error, correct the code segment and recompile
10. Now let's create the JAR we can submit to Spark
```
sbt package
```
11. The JAR should be in lab1/target/scala-2.10/lab5_2.10-1.0.jar
12. Submit the created jar using spark-submit
```
/Users/narjunan/Downloads/spark-1.5.2/bin/spark-submit --class "labs.Lab1" --master local[3] /Users/narjunan/scala_project/lab1/target/scala-2.10/lab5_2.10-1.0.jar
```

#####2) Creating a spark app using IntelliJ     
First install the Scala plugin      
1. Start IntelliJ    
2. Go to Preferences -> Plugins    
3. Search for "Scala". Install and enable the plugin.Restart IntelliJ    
Create a new project in IntelliJ     
1. Select "Create New Project"    
2. Select "Scala" and "SBT" as the project type         
3. Enter a project name "Lab2" and project location    
4. Set SDK to 1.8, SBT to 0.13.8, scala 2.11.7 - All to the latest version    
5. Check "Use auto-imports" and "create directories for empty content roots automatically"    
6. Uncheck "Download sources and docs" and "Download SBT sources and docs"     
7. Click Finish(This may take few minutes)    
8. Open built.sbt and copy paste the below code    
```
val sparkVersion = "1.5.1"

libraryDependencies ++= Seq("org.apache.spark"%% "spark-core" % sparkVersion)
```
9. create new package and add a new file     
10. From "Build" menu, select "make project"