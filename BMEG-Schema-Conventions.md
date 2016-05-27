Schema conventions as of May 27, 2016.

- Each message/node-type has a `name` field. This field is used to uniquely identify data outside of the graph database, e.g. during the import process. 
- Edges<sup id="a1">[1](#f1)</sup>: We are using fields of type `repeated string` to represent edges between nodes. Edge field names start with a description of the edge relationship, followed by the word "Edges" and finally the `name` of the target message. For example, a `Biosample` could have a field `repeated string sampleOfEdgesIndividual` which declares that the `Biosample` is a sample of a certain `Individual`. 
- We prefer "many-to-one" relationships, e.g. multiple `Biosample` nodes may reference a single `Individual`. 
- Some message types have a `source` field, which is used to specify the name of the project from which the data came from, e.g. "TCGA" or "CCLE". (The word `source` is disliked because the term is unclear) 

We have informally agreed on these conventions, and they are subject to change as the schema is refined over time.

<sub><b id="f1">1</b>: Protobuf allows messages to have fields of type `message`. This is one option for edge construction. However, we are avoiding this "containment" of messages within other messages because it adds a level of data hierarchy and dependency which is undesirable for constructing unique top-level graph database nodes.[↩](#a1)</sub>