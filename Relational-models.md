# Lecture 4: Relational Models
## Roadmap
* Data models history
* DDLs: Data definition language
* Integrity Constraints
* DML: Data Manipulation Language Selection Queries
* ER --translate--to--> Relational model

## Data model history
### Information Management System (IMS), 1968
<img src="https://github.com/leighton613/scribenotes/blob/master/pics/ims.png" width="460">

* widely used, runs the world's most workloads
* major U.S. insurance companies use, while may not be adapted by new applications
* tree structure:
 * with data layouts as tree structure;
* Cons:
 * Limited ability to write arbitrary queries, needs for loops to navigate tree structure;
 * Changing hierarchy structure can breaks the whole application
 * Lacks of physical data independence;
* Example: [IBM IMS](https://www-01.ibm.com/software/data/ims/)

### Network Models, CODASYL, 1969
<img src="https://github.com/leighton613/scribenotes/blob/master/pics/network_models.png" width="400">

* connected by named sets
* graph structure
 * uses arrows: 1-many relationship;
 * uses at least one root for accessing the graph;
* Cons:
 * Complex without tool to guide in graph, and have to keep track of where you are in the graph
 * Must load all data while memory is expensive at that time
 * No physical nor logical data independence
* Example: [Oracle CODASYL DBMS](http://www.oracle.com/technetwork/products/rdb/index-086844.html)

### Relational model, 1970