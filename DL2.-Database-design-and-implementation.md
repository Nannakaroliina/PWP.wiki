# Important information for Deadline 2


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 2** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section students must design and implement the database structure (mainly the data model).

In this section you must implement:
<ul>
<li>The database table structure.</li>
<li>The data models (ORM)</li>
<li>Data models access methods (if needed)</li>
<li>Populating the database using the models you have created</li>
<ul>
</bloquote>
<strong>In this section you should aim for a high quality small implementation instead of implementing a lot of features containing bugs and lack of proper documentation.</strong>
<h3>SECTION GOALS:</h3>
<ol>
<li>Understand database basics</li>
<li>Understand how to use ORM to create database schema and populate a database</li>
<li>Setup and configure database</li>
<li>Implement database backend</li>
</ol>
</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 9 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# Database design and implementation

## Database design
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe your database. The documentation must include:
<ul>
<li>A name and a short description of each database model. Describe in one or two sentences what the model represents.</li>
<li>An enumeration of the attributes (columns) of each model. Each attribute must include:
	<ul>
		<li>Its type and restrictions (values that can take)</li>
		<li>A short description of the attribute whenever the name is not explicit enough. E.g. If you are describing the users of a "forum", it is not necessary to explain the attributes "name", "surname" or "address" </li>because their meanings are obvious.
		<li>Characteristics of this attribute (e.g. if it is unique, if it contains default values)</li>
	</ul>
</li>
<li>Connection with other models (primary keys and foreign keys)</li>
<li>Other keys</li>
</ul>
You can use the table skeleton provided below

For this section you can use a visual tool to generate a diagram. Be sure that the digram contains all the information provided in the models. Some tools you can use include: <a href="https://dbdesigner.net">https://dbdesigner.net/</a>, <a href="https://www.lucidchart.com/pages/tour/ER_diagram_tool">https://www.lucidchart.com/pages/tour/ER_diagram_tool</a>, <a href="https://dbdiffo.com/">https://dbdiffo.com/</a>

</bloquote>

</details>

---

:pencil2: *The table can have the following structure*
### wine_type
Represents the different possible types of wine.
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|Integer|Larger than 0|unique identifier|not null, unique|PK| 
|type|String|max length 50|Type of wine, eg., red, white, sparkling|not null|| 

### wine
Represents the actual wine produced.
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|Integer|Larger than 0|unique identifier|not null, unique|PK| 
|name|String|max length 128|Official name|not null|| 
|style|String|Max length 64|Can describe the use, preparation, taste, feel, etc. of the wine||| 
|wine_type_id|Integer|Limited to values in wine_type.id|The type of the wine||FK| 
|producer_id|Integer|Limited to values in producer.id|The wine's primary producer||FK| 
|year_produced|Integer|Limited to values up to the current year|||| 
|alcohol_percentage|Float|Limited to values between 0 and 100|||| 
|volume|Integer|Larger than 0|||| 
|picture|String|Max length 500|S3 bucket url for wine picture||| 
|description|String|Max length 500|||| 
|grape_id|Integer|Limited to values in grape.id|Primary grape used to make the wine||FK| 

### producer
Represents the wineries producing wine.
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|Integer|Larger than 0|unique identifier|not null, unique|PK| 
|name|String|max length 128|||| 
|region_id|Integer|Limited to values in region.id|||FK| 
|description|String|max length 500|||| 

### region
The geographical region where the winery is located.
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|Integer|Larger than 0|unique identifier|not null, unique|PK| 
|name|String|max length 128||not null|| 
|country_id|Integer|Limited to values in country.id|||FK| 

### country
The country where the winery / region is located.
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|Integer|Larger than 0|unique identifier|not null, unique|PK| 
|name|String|max length 64||not null|| 

### grape
Represents the grape varieties used in making wine.
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|Integer|Larger than 0|unique identifier|not null, unique|PK| 
|name|String|max length 64||not null|| 
|region_id|Integer|Limited to values in region.id|Region where the grape is cultivated|not null|FK| 
|description|String|Max length 500|||| 

### Diagram of wine and its associates:

![winedb drawio](https://user-images.githubusercontent.com/94059323/183095877-2d51595c-8fa2-48d2-8e43-fb5d4b6bb34b.png)

### user
Represents the user to access restricted api endpoints.
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|Integer|Larger than 0|unique identifier|not null, unique|PK| 
|username|String|max length 128|Login username|not null||
|password|String|max length 128|Login password|not null|| 
|email|String|max length 128|User email|not null||
|role|String|max length 128|Role defining which endpoints to access||| 

### user diagram
![user drawio](https://user-images.githubusercontent.com/94059323/183095446-e825ccaf-0854-4e05-8720-5617fdaf5d87.png)

:pencil2: *Do not forget to include a diagram presenting the relations*

---

## Database implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>

<strong>The code repository must contain: </strong>
<ol>
<li>The ORM models and functions</li>
<li>A <var>.sql dump</var> of a database or the <var>.db file</var> (if you are using SQlite). You must provide a populated database in order to test your models.</li>
<li>The scripts used to generate your database (if any)</li>
<li>If you are using python, the requirements.txt file.</li> 

<li>A README.md file containing:
	<ul>
		<li>All dependencies (external libraries) and how to install them</li>
		<li>Define database (MySQL, SQLite, MariaDB, MongoDB...) and version utilized</li>
		<li>Instructions how to setup the database framework and external libraries you might have used, or a link where it is clearly explained. </li>
		<li>Instructions on how to setup and populate the database.</li>
	</ul>
</li>
<li> If you are using python a `requirements.txt` with the dependencies</li>
</ol>

</bloquote>

</details>

---

:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

## Resources allocation 
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Planning|Henna & Nanna| 2h | 
|Database Models|Henna|30h| 
|Database Models|Nanna|15h| 
|Documentation|Henna|2h| 
|Documentation|Nanna|1h|
|Database population|Nanna|5h|
|Access Methods|Nanna|5h|
|Access Methods|Henna|5h|
 