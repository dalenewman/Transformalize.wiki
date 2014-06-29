## Fantasy Football Review ##

In this article, I want to demonstrate how to get a quick visual look at the past few years of Fantasy Football data using open source tools.  I will use a dashboard called [Kibana](http://www.elasticsearch.org/overview/kibana).  To use Kibana, the data must stored in [Elasticsearch](http://www.elasticsearch.org).

###Getting the Data###

I found some statistics on [Pro Football Reference](http://www.pro-football-reference.com).  The annual links are [2011](http://www.pro-football-reference.com/years/2011/fantasy.htm), [2012](http://www.pro-football-reference.com/years/2012/fantasy.htm), and [2013](http://www.pro-football-reference.com/years/2013/fantasy.htm).  Clicking on CSV, or Export provides a comma delimited format like this:

---

![Stats](http://fantasy-football-dashboard.s3.amazonaws.com/Stats.png) 

---

The only problem with this data is that the column headers are two lines and they repeat every 29 records.  So, I combine them and remove the repeats.  I put `Fantasy2011.txt`, `Fantasy2012.txt`, and `Fantasy2013.txt` in a folder called `c:\temp\Fantasy`.

###Profile the Data###

One thing I learned from Data Warehousing is that when you start a project, it's a good idea to profile the data you have.  To do this, I'm going to use an open source tool called [Data Profiler](https://github.com/dalenewman/DataProfiler). Dp.exe is a command line tool.  I just give it the file name.  It profiles the data, and opens a summary in my web browser.

```shell
dp.exe c:\temp\Fantasy2011.txt
```
---

![Stats](http://fantasy-football-dashboard.s3.amazonaws.com/DataProfiler.png) 

At a glance:

- I realize I just have 4 positions (QB, RB, TE, and WR).
- I don't recognize VBD.  So, I Google it to find out it stands for *Value Based Drafting*, and it may help rank players.  Here's an explanation from [ESPN](http://sports.espn.go.com/fantasy/football/ffl/story?page=nfldk2k12_vbdwork):
> Simply put, VBD developed as a way to retroactively compare the fantasy usefulness of players at different positions. It seeks to establish a "baseline" player at each position, and then measure the degree to which the best players at each position exceeded their respective baselines. It may have a fancy acronym, but it's the furthest thing imaginable from fancy. In fact, it's kind of a ramshackle, kludgy tool that may get more credit for prescience than it deserves. But I still really like it.

- The fact that their are 564 ranks and only 561 names suggests there may be duplicates, but for my purposes that's not a big deal.
- Thera are a lot of numeric data types, which is good for aggregation on dashboards.

Overall, the data looks relatively clean and ready to use.

###Loading the Data###

To load the data into Elasticsearch, I'm going to use an open source tool called [Transformalize](https://github.com/dalenewman/Transformalize). Transformalize a configuration.

I'm going to setup [NotePad++](http://notepad-plus-plus.org/) to create and execute my Transformalize process.  You can see how to execute commands with NotePad++ [here](http://stackoverflow.com/questions/4614608/execute-commands-with-notepad).  I create this and save it as `Fantasy.xml`.

```xml
	<transformalize>
		<processes>
			<add name="Fantasy">
				<connections>
					<add name="input"
						 provider="folder"
						 folder="c:\temp\fantasy"
						 search-pattern="Fantasy*.txt"
						 delimiter=","
						 start="2" />
				</connections>
				<entities>
					<add name="Stats"/>
				</entities>
			</add>
		</processes>
	</transformalize>
```

This defines a process named `Fantasy`.  It has a file input connection, and an entity named `Stats`.  In this case, the `Stats` represents the `Fantasy*.txt` files.  In order to import them, I need to define their fields (as seen above in the data profile).  To get the fields defined quickly, I run Transformalize in `metadata` mode like this:

```shell
tfl.exe c:\temp\Fantasy\Fantasy.xml {'mode':'metadata'}
```
In `metadata` mode, Transformalize generates and opens a file called `Metadata.xml`.  It contains the file's field definitions.  I copy-paste them into `Fantasy.xml` like this:

```xml
	<transformalize>
		<processes>
			<add name="Fantasy">
				<connections>
					<add name="input"
						 provider="folder"
						 folder="c:\temp\fantasy"
						 search-pattern="Fantasy*.txt"
						 delimiter=","
						 start="2" />
				</connections>
				<entities>
					<add name="Stats">
						<fields>
							<add name="Rank" type="int" ></add>
							<add name="Name" length="23" ></add>
							<add name="Team" length="4" ></add>
							<add name="Age" type="int" ></add>
							<add name="Games" type="int" ></add>
							<add name="GamesStarted" type="int" ></add>
							<add name="PassingCmp" type="int" ></add>
							<add name="PassingAtt" type="int" ></add>
							<add name="PassingYds" type="int" ></add>
							<add name="PassingTD" type="int" ></add>
							<add name="PassingInt" type="int" ></add>
							<add name="RushingAtt" type="int" ></add>
							<add name="RushingYds" type="int" ></add>
							<add name="RushingYA" type="single" ></add>
							<add name="RushingTD" type="int" ></add>
							<add name="ReceivingRec" type="int" ></add>
							<add name="ReceivingYds" type="int" ></add>
							<add name="ReceivingYR" type="single" ></add>
							<add name="ReceivingTD" type="int" ></add>
							<add name="FantPos" length="3" ></add>
							<add name="FantPoints" type="int" ></add>
							<add name="VBD" type="int" ></add>
							<add name="PosRank" type="int" ></add>
							<add name="OvRank" type="int" ></add>
						</fields>
					</add>
				</entities>
			</add>
		</processes>
	</transformalize>
```
Now I execute Transformalize to test what I have configured so far:

```shell
tfl.exe c:\temp\Fantasy\Fantasy.xml
```
It produces log output like this:

```shell
00:14:13 | Info | Fantasy | All................. | Detected configuration update.
00:14:14 | Warn | Fantasy | All................. | No output connection detected.  Defaulting to internal.
00:14:14 | Info | Fantasy | All................. | Adding TflHashCode primary key for Stats.
00:14:14 | Info | Fantasy | Stats............... | Reading Fantasy2011.txt
00:14:14 | Info | Fantasy | Stats............... | Completed 564 rows in ConcatOperation (TflHashCode): 0 seconds.
00:14:14 | Info | Fantasy | Stats............... | Completed 564 rows in GetHashCodeOperation (TflHashCode): 0 seconds.
00:14:14 | Info | Fantasy | Stats............... | Completed 564 rows in TruncateOperation: 0 seconds.
00:14:14 | Info | Fantasy | Stats............... | Processed 0 inserts, and 0 updates in Stats.
00:14:14 | Info | Fantasy | All................. | Process affected 0 records in 00:00:00.2831019.
```

The output confirms I am able to import 564 rows from the file.

At this point, it doesn't store them.  Moreover, it only loads one of the three files.  So, I add an output connection to Elasticsearch, and change the input connection from a `file` provider to a `folder` provider.  I set a search pattern to get all three `Fantasy*.txt` files.  Here are the connections now:

```xml
	<connections>
		<add name="input"
			 provider="folder"
			 folder="c:\temp\fantasy"
			 search-pattern="Fantasy*.txt"
			 delimiter=","
			 start="2" />
		<add name="output"
			 provider="elasticsearch"
			 server="localhost"
			 port="9200" />
	</connections>
```

####Elasticsearch Setup####

The folks at Elasticsearch have made it very easy to setup.  All you have to do is:

+ Have a Java runtime
+ Set your JAVA_HOME variable
+ Download Elasticsearch
+ Decompress it
+ Switch to it's `bin` folder and run `elasticsearch`

It even comes with a slick utility to install and run a 32-bit or 64-bit service.

---

Transformalize needs to initialize the Elasticsearch output.  To do this, it will:

+ Create an index named after the process: `fantasy`
+ Create a type mapping named and modeled after the entity: `stats`.
 
By default, Elasticsearch will use the `standard` full-text analyzer on text.  Instead of that, I want it to use the `keyword` analyzer.  So, underneath the `<connections/>` collection, I add this:

```xml
	<search-types>
		<add name="default" analyzer="keyword" />
	</search-types>
```

The `keyword` analyzer treats all the text like single terms, even if there is more than one word.  This is what I want, since I don't plan to search the data, but visualize it instead.  Now I am ready to initialize the output, so I run Transformalize in `init` mode.

```shell
tfl.exe c:\temp\Fantasy\Fantasy.xml {'mode':'init'}
```
It produces a brief output log:

```shell
00:35:14 | Info | Fantasy | All................. | Adding TflHashCode primary key for Stats.
00:35:14 | Info | Fantasy | All................. | Initialized TrAnSfOrMaLiZeR output connection.
00:35:14 | Info | Fantasy | All................. | Initialized output in 00:00:00.3962501.
```

The log output says it initialized the output, but I need proof, so I check for the mapping using my browser.  I just have to indicate the index and type name and specify _mapping like this:

```shell
http://localhost:9200/fantasy/stats/_mapping
```
    
Elasticsearch returns a JSON response like this:

```js
	{
		"fantasy" : {
			"mappings" : {
				"stats" : {
					"properties" : {
						"age" : {
							"type" : "integer"
						},
						"fantpoints" : {
							"type" : "integer"
						},
						"fantpos" : {
							"type" : "string",
							"analyzer" : "keyword"
						},
						"games" : {
							"type" : "integer"
						},
						"gamesstarted" : {
							"type" : "integer"
						},
						"name" : {
							"type" : "string",
							"analyzer" : "keyword"
						},
						"ovrank" : {
							"type" : "integer"
						},
						"passingatt" : {
							"type" : "integer"
						},
						"passingcmp" : {
							"type" : "integer"
						},
						"passingint" : {
							"type" : "integer"
						},
						"passingtd" : {
							"type" : "integer"
						},
						"passingyds" : {
							"type" : "integer"
						},
						"posrank" : {
							"type" : "integer"
						},
						"rank" : {
							"type" : "integer"
						},
						"receivingrec" : {
							"type" : "integer"
						},
						"receivingtd" : {
							"type" : "integer"
						},
						"receivingyds" : {
							"type" : "integer"
						},
						"receivingyr" : {
							"type" : "double"
						},
						"rushingatt" : {
							"type" : "integer"
						},
						"rushingtd" : {
							"type" : "integer"
						},
						"rushingya" : {
							"type" : "double"
						},
						"rushingyds" : {
							"type" : "integer"
						},
						"team" : {
							"type" : "string",
							"analyzer" : "keyword"
						},
						"tflbatchid" : {
							"type" : "long"
						},
						"tflhashcode" : {
							"type" : "integer"
						},
						"vbd" : {
							"type" : "integer"
						}
					}
				}
			}
		}
	}
```

The mapping looks perfect.  So I'll go ahead and run Transformalize in regular (default) mode now:

```shell
tfl.exe c:\temp\Fantasy\Fantasy.xml
```
---

```shell
00:49:20 | Info | Fantasy | All................. | Adding TflHashCode primary key for Stats.
00:49:21 | Info | Fantasy | Stats............... | Reading Fantasy2011.txt
00:49:21 | Info | Fantasy | Stats............... | Reading Fantasy2012.txt
00:49:21 | Info | Fantasy | Stats............... | Reading Fantasy2013.txt
00:49:21 | Info | Fantasy | Stats............... | Completed 1740 rows in ConcatOperation (TflHashCode): 1 second.
00:49:21 | Info | Fantasy | Stats............... | Completed 1740 rows in GetHashCodeOperation (TflHashCode): 1 second.
00:49:21 | Info | Fantasy | Stats............... | Completed 1740 rows in TruncateOperation: 1 second.
00:49:21 | Info | Fantasy | Stats............... | Processed 1740 inserts, and 0 updates in Stats.
00:49:21 | Info | Fantasy | All................. | Process affected 1740 records in 00:00:01.1119670.
```
It appears to have loaded everything correctly.  I'll do a quick check in Elasticsearch:

```shell
http://localhost:9200/fantasy/stats/_search?q=*:*&size=0
```
---
```js
	{
		"took" : 1,
		"timed_out" : false,
		"_shards" : {
			"total" : 5,
			"successful" : 5,
			"failed" : 0
		},
		"hits" : {
			"total" : 1740,
			"max_score" : 0.0,
			"hits" : []
		}
	}
```
Yeap, 1740 hits.  Perfect.

###Viewing the Data###

####Kibana Setup###

Kibana is a client-side web application.  It's all .html, javascript, and css.  Just put it on a web server and you're ready to go.  It put the latest version in my `c:\inetpub\wwwroot\kibana` folder and browse to it.

---

![Kibana 3 Introduction](http://fantasy-football-dashboard.s3.amazonaws.com/Kibana3Introduction.png) 

---

I click on the Blank Dashboard link, then the cog (settings) button.  I just set the index for now:

![Kibana 3 Settings Index](http://fantasy-football-dashboard.s3.amazonaws.com/DashboardSettingsIndex.png) 

---

Then, I add a row with a table panel.  This will let me see the data points:

![Kibana 3 Table](http://fantasy-football-dashboard.s3.amazonaws.com/Kibana3Table.png)

I can see right away that the year is missing.  Moreover, I don't want the asterisk and plus sign next to the name.

####Loading the Data (again)####

Because I want new fields and want to modify the `name` field, I have to re-visit my Transformalize configuration.

As it happens, when you load data files with Transformalize, it adds a `TflFileName` to the row.  So, I can grab the year from the file name.  I'll go one step further and make an actual date out of it as well, because I know Kibana requires dates in some panels.
```xml
	<fields>
		<add name="Rank" type="int" ></add>
		<add name="Name" length="24" >
			<transforms>
				<add method="trimend" trim-chars="*+" />
			</transforms>
		</add>
		...
	</fields>
	<calculated-fields>
		<add name="Year" type="int">
			<transforms>
				<add method="trimend" trim-chars=".txt" parameter="TflFileName" />
				<add method="right" length="4" />
				<add method="convert" to="int" />
			</transforms>
		</add>
		<add name="YearDate" type="datetime">
			<transforms>
				<add method="csharp" script="return new DateTime(Year,1,1);" parameter="Year" />
			</transforms>
		</add>
	</calculated-fields>
	...
```
Here is an outline of the transformations added above:

+ **Name**
	+ Trim off the `*` and `+` characters.
+ **Year**
	+ Trim off the extension `.txt` from `TflFileName`
		+ `"c:\temp\fantasy\Fantasy2011.txt"` becomes `"c:\temp\fantasy\Fantasy2011"`
	+ Take the right 4 characters.
		+ `"c:\temp\fantasy\Fantasy2011"` becomes `"2011"`
	+ Convert it to an integer.
		+ `"2011"` becomes `2011`
+ **YearDate**
	+ Use the newly created `Year` and c# code to create a date.
		+ `2011` becomes `2011-01-01`

Now that I've cleaned up the data, I go back to the dashboard and set the timepicker and a histogram panel to use `yeardate`.

![TimePicker](http://fantasy-football-dashboard.s3.amazonaws.com/SetTimePicker.png)

---

![Histogram](http://fantasy-football-dashboard.s3.amazonaws.com/WithHistogram.png)

---

Before I forget, I want to mention that each row in the table panel can expand to show all the data:

![Detail](http://fantasy-football-dashboard.s3.amazonaws.com/TableDetail.png)

Seeing all the data gives me ideas.  I decide to make some `term` charts based on the age, team, and position:

![Kibana 3 Table](http://fantasy-football-dashboard.s3.amazonaws.com/TermsWidget.png)

---

![Charts](http://fantasy-football-dashboard.s3.amazonaws.com/Charts.png)

---

The cool thing about most of the panels is that they are interactive.  In the charts above, it appears that New Orleans is the highest scoring team and 25 is the optimal age.  But, if I click on the RB position, things change.  It appears that running backs do better when they are 26 years old:

![Interactive](http://fantasy-football-dashboard.s3.amazonaws.com/Interactive.png)

Here are a couple ways to look at players (by points or VBD):

![Players](http://fantasy-football-dashboard.s3.amazonaws.com/ByPlayers.png)

Hovering over the bars shows their name.  The main reason I chose the `keyword` analyzer for names is so they show up as full names.  The `standard` analyzer would break the name into first and last.  In that case, the last name `Johnson` may have done well because of Calvin and Chris' high numbers, but this doesn't help us distinguish the best players.

The dashboard gets even better if you have many time stamped events occurring on the `histogram` panel, and/or you have longitude and latitude to plot location on the `bettermap` panel.

##Conclusion##
With the help of four freely available tools, I demonstrated how to get a visual look at the last three seasons of Fantasy Football statistics.  There wasn't any coding involved; just configuration.  An important take away, is that what I demonstrated may be applied to any structured data.