##GAEA Schema conventions as of June 20, 2016.  
BMEG is a specific point example of GAEA schema standards.

- Each message has a `gid` field. This field is used to uniquely identify data outside of the graph database, e.g. during the import process. Each `gid` starts with the type of the message followed by a colon, e.g. `biosample:CCLE-KASUMI1_HAEMATOPOIETIC_AND_LYMPHOID_TISSUE`
- In the Proto file, by default every message is considered to be the base type of a vertex. To define an edge type, create a message with a name ending with 'Edge'.
- Edges<sup id="a1">[1](#f1)</sup>: We are using fields of type `repeated string` to represent edges between nodes. Edge field names start with a description of the edge relationship, followed by the word "Edges". For example, a `PhenotypeAssociation` could have a field `repeated string hasContextEdges` which points to names of messages which are part of the context for that `PhenotypeAssociation`. The value of the edge field is the `name` of the target message.
- It follows that edges are now polymorphic, meaning that an edge field can point to multiple types of messages depending on use. When constructing edges between nodes during the data import stage, the edge "target" type can be inferred from the prefix of the `name`.<sup id="a2">[2](#f2)</sup>
- Because edges are polymorphic, they could point to anything. In order to provide guidance about the intended/logical target message types, we are encoding possible target types in leading comments before the edge declaration, in the format seen below:

```
message PhenotypeAssociation {
    string gid = 1;

    // Target: VariantCall Biosample Individual Feature
    repeated string hasGenotypeEdges = 2;

    // Target: Phenotype
    repeated string hasPhenotypeEdges = 3;

    // The context is unique to the PhenotypeAssociation. Could involve Drug or Evidence.
    // Target: Drug Evidence
    repeated string hasContextEdges = 4;

    // Additional information about the context
    map<string, string> info = 5;    
}
```
Using this format is encouraged for construction of schema diagrams and possibly other purposes.

- We prefer "many-to-one" relationships, e.g. multiple `Biosample` nodes may reference a single `Individual`. 
- Some message types have a `source` field, which is used to specify the name of the project from which the data came from, e.g. "TCGA" or "CCLE". (The word `source` is disliked because the term is unclear) 

We have informally agreed on these conventions, and they are subject to change as the schema is refined over time.

<sub><b id="f1">1</b>: Protobuf allows messages to have fields of type `message`. This is one option for edge construction. However, we are avoiding this "containment" of messages within other messages because it adds a level of data hierarchy and dependency which is undesirable for constructing unique top-level graph database nodes.[↩](#a1)</sub>

<sub><b id="f2">2</b>: Protobuf's [`OneOf`](https://developers.google.com/protocol-buffers/docs/proto#oneof) could serve the purpose of polymorphic edges, but they would then be containments and not references.[↩](#a2)</sub>