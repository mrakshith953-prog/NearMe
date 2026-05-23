# Ex03 Places Around Me
## Date: 23/05/2026

## AIM
To develop a website to display details about the places around my house.

## DESIGN STEPS

### STEP 1
Create a Django admin interface.

### STEP 2
Download your city map from Google.

### STEP 3
Using ```<map>``` tag name the map.

### STEP 4
Create clickable regions in the image using ```<area>``` tag.

### STEP 5
Write HTML programs for all the regions identified.

### STEP 6
Execute the programs and publish them.

## CODE
## Map.html
```
<img src="map.png" usemap="#image-map">

<map name="image-map">

    <area shape="circle" coords="640,258,30"
          href="hotel.html" title="Hotel Hills">

    <area shape="circle" coords="912,230,30"
          href="temple.html" title="Murugar Temple">

    <area shape="circle" coords="931,587,30"
          href="hospital.html" title="Government Hospital">

    <area shape="circle" coords="443,710,30"
          href="caterpillar.html" title="Caterpillar India Pvt Ltd">

    <area shape="circle" coords="552,622,30"
          href="cinemas.html" title="Grand Cinemas">

</map>

```
## place1.html
```
<html>
<head>
<title>Hotel Hills</title>
</head>

<body bgcolor="lightyellow">

<h1 align="center">HOTEL HILLS - HOSUR</h1>

<p>
Hotel Hills is one of the well-known hotels in Hosur. It offers comfortable
rooms, quality food, banquet halls, and excellent customer service.
Many tourists and business travelers prefer Hotel Hills because of its
convenient location and modern facilities.

The hotel provides restaurant services, conference halls, Wi-Fi facilities,
and parking areas. Visitors enjoy a pleasant stay with friendly hospitality.
</p>

</body>
</html>
```
## place2.html
```
<html>
<head>
<title>Murugar Temple</title>
</head>

<body bgcolor="mistyrose">

<h1 align="center">MURUGAR TEMPLE - HOSUR</h1>


<p>
Murugar Temple is a famous Hindu temple dedicated to Lord Murugan.
The temple attracts devotees from Hosur and nearby districts.

The temple is known for its peaceful atmosphere, beautiful architecture,
and religious festivals. During important celebrations such as Thaipusam
and Panguni Uthiram, thousands of devotees visit the temple for worship.
</p>

</body>
</html>
```
## place3.html
```
<html>
<head>
<title>Government Hospital</title>
</head>

<body bgcolor="lightgreen">

<h1 align="center">GOVERNMENT HOSPITAL - HOSUR</h1>



<p>
Government Hospital Hosur is one of the major healthcare centers in the region.
It provides affordable medical treatment for thousands of patients every day.

The hospital offers emergency care, outpatient services, maternity care,
surgery facilities, laboratory services, and various health programs.
Dedicated doctors and healthcare workers serve the public efficiently.
</p>

</body>
</html>
```
## place4.html
```
<html>
<head>
<title>Grand Cinemas</title>
</head>

<body bgcolor="lightblue">

<h1 align="center">GRAND CINEMAS - HOSUR</h1>


<p>
Grand Cinemas is a popular entertainment destination in Hosur.
It features modern movie screens, digital sound systems, and comfortable seating.

People visit Grand Cinemas to watch the latest Tamil, Telugu, Hindi,
and English movies. The theatre also provides snack counters,
online ticket booking, and family-friendly facilities.
</p>

</body>
</html>
```
## place5.html
```
<html>
<head>
<title>Caterpillar India Pvt Ltd</title>
</head>

<body bgcolor="lightcyan">

<h1 align="center">CATERPILLAR INDIA PVT LTD - HOSUR</h1>



<p>
Caterpillar India Pvt Ltd is a leading manufacturing company located in Hosur.
The company manufactures construction and mining equipment used worldwide.

The Hosur facility contributes significantly to industrial growth and employment.
It uses advanced technology, skilled engineers, and modern production systems
to manufacture high-quality machinery for global markets.
</p>

</body>
</html>
```



## OUTPUT
![alt text](map.png)
![alt text](1.png)
![alt text](2.png)
![alt text](3.png)
![alt text](4.png)
![alt text](5.png)


## RESULT
The program for implementing image maps using HTML is executed successfully.
