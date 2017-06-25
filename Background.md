## Goal
The goal of the proposed Cornering-Assistance-Application is to warn drivers ahead of upcoming dangerous curves via a smartphone application. When a driver approaches a dangerous curve, a smartphone application shall signal warnings and give assistance tips according to current conditions, for instance radius or length of the curve.

## Overview of the Architecture
 ![](https://github.com/hiasel/cornering-assistance/blob/master/wiki_pictures/architecture.png)
## Components

The project is split up into 5 main components:
1. Android Application
2. Local Cache
3. AWS Lambda Analysis
4. MongoDB Cache
5. WebPortal

## Idea of the algorithm

#### 1. 
The **Android Application** is responsible for giving warnings to the user when a dangerous curve is ahead. Since the driver is moving, the application needs information about upcoming curves from the current location.
As soon as the the smartphone reports new locations, the application checks if there are curves ahead.

#### 2.
Upcoming curves are stored in a local database using SQLite. On every location update, first the local database is queried to find the curve that is closest to the current location.
Curves are stored within a bounding box around the driver's current location. As long as the driver is moving within this bounding box, all calculations can be done locally. Only when the driver moves outside the bounding box, the Analysis component is queried for new curve information.


#### 3. 
Curve information is received from the Analysis component that is implemented using **AWS Lambda**.
As soon as a new location is arriving at AWS Lambda, curves are calculated around the driver's location.
Based on the location of the driver, a bounding box is created. Curves are only calculated within this bounding box. To calculate curves, Map data from OpenStreetMap is queried within the bounding box using Overpass API (http://wiki.openstreetmap.org/wiki/Overpass_API).

##### Bounding Box
To avoid that bounding boxes are overlapping, the boxes are calculated based on GeoHashes(See: https://en.wikipedia.org/wiki/Geohash). Every geohashed location, depending on the chosen precision, is covered by a fixed bounding box. 
The bounding box of a GeoHash is calculated using https://github.com/kungfoo/geohash-java.
The size of the bounding box can be dynamically adjusted in the WebPortal.

##### Curve Detection
Every road queried from OverpassAPI is stored as a **Way** (http://wiki.openstreetmap.org/wiki/Way).
Each Way consists of multiple **Nodes**. A node contains latitude and longitude.
To detect curves, all nodes of a way are iterated as a sequence of three connecting nodes A-B-C that make up a triangle. The lines A-B and B-C then form two segments. For each segment, bearings (=the direction the segment is heading in degrees between 0°-359°) can be calculated.
If the bearing between two consecutive segments exceeds a specific threshold (for instance 3°), the segments are considered a curve. Otherwise the two segments are straight to each other.
Using this technique it is possible to detect curves and calculate properties such as radius or length.
A similar technique is described in detail here: http://roadcurvature.com/technology/

#### 4.
To reduce queries to OpenStreetMaps and serve requests faster, curve information is cached to a MongoDB Database. For this project a (free) cluster has been setup using AtlasDB (https://www.mongodb.com/cloud/atlas).

#### 5.
Via a Web Application it is possible to influence the detection algorithm and visualize detected curves on a map. For instance it is possible to declare when (i.e. how many meters before the curve) the application shall report warnings. It is also possible to classify curves into three categories using the radius:
* dangerous
* medium
* easy

The bounding box can be set dynamically by specifying the number of characters that are used for geohashing. The larger the precision of the GeoHash, the smaller the bounding box will be. 
The WebApplication is connected to the MongoDB Cluster. When a user changes parameters or rules, updates are stored in the Database. The Curve Detection running in AWS always uses the latest changes of the parameters and rules.