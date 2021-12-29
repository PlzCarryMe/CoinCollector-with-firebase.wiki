
# Content version history:
       Time          Ver	       Author	             Changes/improvement
    14 Dec 2021      1.0	  Theofilus Ricco     	        initial release

			
		
# Table of Content
   [Content version history](https://github.com/PlzCarryMe/CoinCollector-with-firebase/wiki/Home/_edit#content-version-history)  
1. [Introduction](https://github.com/PlzCarryMe/CoinCollector-with-firebase/wiki/Home/_edit#1introduction)
2. [Technical Overview](https://github.com/PlzCarryMe/CoinCollector-with-firebase/wiki/Home/_edit#2technical-overview)  
2.1 Target System Requirements  
2.2 Tools Used  
2.3 Engines & Middleware  
2.4 File Format  
2.5 Technical Code  
3. [Technical Feature](https://github.com/PlzCarryMe/CoinCollector-with-firebase/wiki/Home/_edit#3technical-feature)  
3.1 Feature A  
3.2 Feature B  
4. [Technical Design](https://github.com/PlzCarryMe/CoinCollector-with-firebase/wiki/Home/_edit#4technical-design)  
4.1 System Architecture  
4.2 Class Diagram  
4.3 Database Diagram  
5. [Administrative Data](https://github.com/PlzCarryMe/CoinCollector-with-firebase/wiki/Home/_edit#5administrative-data)  
5.1 Server  
5.2 Database  
5.3 Other  
6. [Reusable Codes](https://github.com/PlzCarryMe/CoinCollector-with-firebase/wiki/Home/_edit#6reusable-codes)   
7. [Other Notes](https://github.com/PlzCarryMe/CoinCollector-with-firebase/wiki/Home/_edit#7other-notes)  

## 1.	Introduction
 CoinCollector adalah game clicker casual dimana pemain mengumpulkan coin dengan click layar ataupun dari passive income. 

###   1.1 Purpose & Objective
 CoinCollector sangat cocok dimainkan oleh pemain casual yang tidak memiliki banyak waktu bermain alias sibuk. Tujuan dari game ini adalah untuk mengumpulkan coin sebanyak-banyaknya hingga mencapai tingkat Boss perusahaan.


### 1.2	Project Scope
Pada game ini akan diimplementasikan fitur-fitur berikut:

* Upgrade level dengan coin yang didapat
* Coin bertambah secara Exponensial
* Coin bertambah dengan sendirinya ketika offline (Idle)
* Animasi coin yang menarik
* Mengumpulkan Achievement & hidden achievement
* Upload progress game di Cloud


## 2.	Technical Overview

### 2.1	Target System Requirements
>Platform/OS: Android 4.1+  
>RAM: Minumum 512MB / Recommended 2GB  


### 2.2	Tools Used
    Users	         Tool	           Use
    Prog            Unity          2018.3.3f1
    Prog           Java SDK     jdk_v1.8.0 and jre_v1.8.0

		
### 2.3	Engines & Middleware
* Game ini akan dibuat dengan menggunakan Unity2D game engine.  
* Firebase dipakai untuk menyimpan progress pemain secara online


### 2.4	File Format
    File type	Extension	Description
    Assets           .png         Image used in game
    Assets           .json           Save data
    Code script      .cs             Game script		
    		

### 2.5	Technical Code
### 2.5.1	Technical specification
    Type	                Description
    Platform:              Android Mobile
    Programming language:         C#
	

## 3.	Technical Feature
### 3.1	Fitur A
Klik layar untuk mendapat gold

### 3.1.1	Solution 1  
Memakai Panel dalam Canvas untuk Tap detection

### 3.1.2	Solution 2
Memakai button sebesar layar tap

### 3.1.3	Selected Implementation
Memakai Panel dalam Canvas karena tidak mengganggu layar, fleksibel dan mudah di setting.  
  

### 3.2	Fitur B
Menyimpan progress game

3.2.1	Solution 1  
Menyimpan dalam bentuk .json di dalam Device

3.2.2	Solution 2  
Menyimpan dalam bentuk .json di Cloud dengan Firebase

3.2.3	Selected Implementation  
Menyimpan progress game dalam Firebase sangat mudah dilakukan dan pemain pun tidak perlu takut kehilangan progress jika terjadi masalah dalam device pemain karena data dengan aman dan otomatis tersimpan dalam Cloud.


## 4.	Technical Design
4.1	Class Diagram  


4.2	Activity Diagram  





## 5.	Administrative Data  
\-

## 6.	Reusable Codes
\-

## 7.	Other Notes
\-


