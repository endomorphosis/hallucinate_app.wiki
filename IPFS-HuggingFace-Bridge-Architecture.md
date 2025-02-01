**Solution Introduction**

***

The goal of this is an edge focused MLOPS framework, that uses libp2p and IPFS (Interplanetary file system) for networking and networked file system, and allows peers in the network to share with each other what file hashes they have in their repository, what AI models they provides inference for, and what model and data metadata it has received from others. Files added to the IPFS daemon “bucket” are indexed with an embedding model, and a knowledge graph is generated about the data, which then can be queried by the language model.

Peers can join multiple pubsub (publish/subscribe) queues, and when a request is made from a member of its peer group, batched inference can be used to keep the queue low, and meanwhile optimizing the compute efficiency of edge compute nodes, by both reducing the amount of network traffic needed to download models multiple times, but also by using the hardware resources more efficiently, and being able to share results from peer to peer reduces the network load in a “hub and spoke” network topology, when the peers are  topologically closer neighbors than the data center. 
Company’s Competitive Edge. We believe by pushing as much of the compute to the edge, we can achieve overall lower latency times compared to datacenter compute, if there are sufficient compute nodes running at the edge, which can be made more easily amenable once the webNN (web neural network) standards are approved. This will allow the browser itself to request machine learning compute from the operating system, and from inside of a web browser or electron app. To perform inference, a IPFS content id (CID) points to code and data that can be retrieved via IPFS, and then packaged into a wasm (web assembly) container, to then be executed either at the edge or by another trusted peer, we also have a three.js animated avatar that can provide an interface between the user and the language modeling tasks.

**Alignment**

***

The advantage of using libp2p as a communication layer is that it has resilient routing, so that you can route these files even in situations where traditional cloud hosting services would not work, and that it can do so in a latency tolerant way, given that the Interplanetary file system is designed to tolerate interstellar file transfer to satellites orbiting other planets, and finding a route to the public internet with even sporadic connections. 

Then each peer in the network can advertise what resources it can make available to other peers, as a form of ad-hoc micro services architecture, whereby a language model can compose a “toolbox” of all the models and repositories hosted by its peers, and orchestrate requests to those peers to compose a final work product.

The advantage of using IPFS as a data lake layer, is that content address hashing prevents many of the issues that you expect with multi-writer databases, where one user is trying to update the same area in the global state that another person is, and uses IPLD a “merkle tree” (which is what Git uses) provides a data structure where multiple users can read / write data to the global state, and eventually “merge” the data just as git does by using a “logical clock” to determine the order in which the leaves of the tree occurred. This allows all of the devices onto the network to have a globally addressable file system from which they can publish and retrieve works, and expose that in a UnixFS interface that can be read by filesystem bindings, and read / written “local first” with changes propagated outward in the network.

https://research.protocol.ai/publications/merkle-crdts-merkle-dags-meet-crdts/psaras2020.pdf
```
import fsspec
with fsspec.open("ipfs://QmZ4tDuvesekSs4qM5ZBKpXiZGun7S2CYtEZRB3DYXkjGx", "r") as f:
    print(f.read())
#or
with fs.open(“/mnt/kubo/fs/QmZ4tDuvesekSs4qM5ZBKpXiZGun7S2CYtEZRB3DYXkjGx”, “r”) as f:
    print(f.read())
# your decryption algorithm here
```

The advantage of Interplanetary linked Data, is that it will allow you to link your data in a graph structure that can be traversed, or composed with a schema into almost any other data type, e.g. Apache Arrow, JSON, XML, etc, while at the same time being able to be packaged up and served on a peer to peer network with low latency. What that means is that if I have a document that I am indexing for this vector search and knowledge graph, that I can serialize the text and attach it to a hashed address, which I can then link to another binary object containing the search embedding vector, and another one by a matrix that contains the knowledge graph of the document, then the AI agent can “walk through” that linked data as it composes the work product to be sent to the user.

The these ML ops architecture choices lead to a natural paradigm where you can more easily work on a “dataflow programming” paradigm, which means that we create little “data ponds” and we setup pipelines from one to the other, and each pipeline is supposed to filter or augment the input data and fill up another pond with data, so for example filtering out medical data of an entire health system, to find specific cures for specific diseases, with a series of analysis pipelines. You might have seen with something like Apache Kafka and Spark, but instead using web neural networks, ipfs and libp2p as the compute / data storage layer, with the advantage being that everything runs in javascript and can either be ran in a server environment or in a client browser or electron app environment, and on any hardware device. 

**Solution’s Advantages**

***

This solution’s advantage to some other products in the space, is that I’m keeping the parts of the code modularization, and mostly as extensions around the already existing Huggingface API, so that there will be minimal changes needed to a python stack, while preparing for WebNN to be released from draft stage by the w3 consortium, which will allow the Huggingface Transformers.js library to be implemented in traditional web development frameworks and the inference to be ran on the clients device rather than expecting the client to manage code dependencies and technical debt to even deliver the compute environment, because it runs entirely in the browser.

Moreover because its “local first”, once you download all the model weights and datasets you need for your work, you can completely take the device offline, completely encrypt the disk and pull own the networking card, it should still be able to perform inference and switch between the models it needs to use as “tools”, even without needing to send a single API request to another computer.

**Solution’s Disadvantages**

***

This is a greenfield project, i.e. work that nobody else is doing, so a lot of the work is essentially custom one off work, and it relies on dependencies for technology that is relatively new, and while IPFS has been out for 10 years, that is nothing compared to mature file systems like ZFS, NTFS, EXT4, etc, and even some newer technologies have been rolled into the specification as it has matured, and perhaps may still mature yet further and perhaps with breaking changes, but most likely backwards compatible changes. 

An example of that is that the protocol labs people created a “proof of storage”, but created a new “CAR Archive” metadata standard, so that “proof of delivery” can be implemented in the Filecoin architecture, which provides a monetary incentive for peers to store files on IPFS on behalf of other peers such as The Internet Archive, U.C. Berkley, or any person who wants files stored on the network.

It is likely that this protocol or one like it will be eventually adopted as a standard, because there is a need for something like this to exist, but I cannot guarantee that the standard that I am creating is going to be the standard in the future, given that there are tech companies with bigger pockets and more influence than me, but that I will have to adapt this work to the standards as they evolve over time.

**Degree of Innovation**

***

This micro service architecture is completely different than what most people are running, which typically has some docker containers from github repositories that are glued together with kubernetes, in that both it does not have the bloat that running the containers involves, but also that its supposed to be a tightly coupled set of tools, that abstract away the data structures and model inference code into plug and play components that can be imported by reference by the content id hash of the resource, as long as the datatype e.g. “pdf, xls, png”, matches the datatype that the models support, and then these two can be combined to construct a knowledge graph out of those two things,  and this knowledge graph acts as a bridge between the symbolic representations and the neural networks, so that humans and neural networks can come to a common representation about what the data actually means.

**In Deployment**

***

I am using this architecture to generate structured data about the legal corpus, because our system of laws are not based on “next token prediction”, e.g. the frequency of when two words appear together, instead of the words is a part of a structured “legal system”, which has evolved and changed over time. Therefore to construct a “formal system” of laws, the texts that make up the laws, constitution, and case law, must be synthesized into a sort of knowledge graph. From that knowledge graph a sort of “first order logic” can be derived, which can be used as a reinforcement learning model to provide a “reward” and “loss” to adjust the language model outputs when it “hallucinates” 

This architecture is currently being developed as an educational aide, in collaboration with Intel Corporation and LAION (Large Artificial Intelligence Open Network), as the means to construct a graph rag pipeline and 3d avatar to educate students around the world, and as a low risk demonstration of the use of the technology to retrieve facts and synthesize disparate sources of information using GraphRag (Graph Retrieval Augmented Generation)

https://www.intel.com/content/www/us/en/developer/articles/technical/bud-e-ai-assisted-education-for-all.html

https://huggingface.co/datasets/laion/LAION-Audio-300M

https://huggingface.co/datasets/laion/English-ConcatX-Abstract

https://huggingface.co/datasets/laion/German-ConcatX-Abstract

The other use of the technology is being developed as a paralegal, given that the state of Oregon has an acute attorney shortage, but because of the risk in generating incorrect answers, the for this purpose is delayed until such a time as we can secure insurance from the Oregon State Bar for its use as a paralegal assistant.

https://docs.google.com/presentation/d/1_PejXm_nDP_b_Vig_WcnUh4WkFsSy2U0-ERQP2SD6-4/edit?usp=sharing

https://huggingface.co/datasets/laion/Caselaw_Access_Project_embeddings

**UML Diagrams**

***

![357736268-9b1695ee-a3d0-41bf-a010-8757d6138ca1](https://github.com/user-attachments/assets/f848cf44-e3f6-4856-8028-ac043638e1aa)
![357108775-19cd87d5-d049-467c-a5ea-b53a636b6422](https://github.com/user-attachments/assets/0ba5c0e6-336e-4115-8851-c9e8e7623140)

**Project Tracking**

***

https://github.com/users/endomorphosis/projects/1/views/9
