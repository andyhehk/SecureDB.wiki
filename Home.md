Database-as-a-Service (DaaS) is widely adopted by many companies nowadays. Under the DaaS model, a data owner (DO) uploads its data to a service provider (SP) which hosts high performance machines and sophisticated database software to process queries on behalf of the DO. The SP thus provides storage, computation and administration services. There are numerous advantages of outsourcing database services, such
as highly scalable and elastic computation to handle bursty workloads.

However, the service provider is not always trusted, an adversary can exploit software vulnerabilities to gain unauthorized access to servers; curious or malicious administrators at a hosting or application provider can snoop on private data; and attackers with physical access to servers can access all data on disk and in memory.

Therefore, we develop a new secure processing system named SDB, which can processing SQL queries on encrypted data directly at the service provider side. In this case, no sensitive information will be leaked at SP. 

## User Documentation
There is a small corpus of helpful documents on SDB. 

* [Slides for SDB](http://www4.comp.polyu.edu.hk/~cszahe/publications/sdb-sigmod.pptx)
* [Paper describes our main idea](http://www.cs.hku.hk/research/techreps/document/TR-2014-03.pdf) 
* [Paper briefly talks about our system implementation](http://www.vldb.org/pvldb/vol8/p1876-he.pdf) 
* [[SDB User Guide]] A tutorial talks about how to use SDB.

## Developer Documentation
For people who are interested in contributing:

[[Developer Guide]]