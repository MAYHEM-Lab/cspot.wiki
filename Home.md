# Overview of CSPOT

CSPOT is an acronym for C-language Serverless Platform of Things.  It is am empirical coding experiment that amalgamates "Serverless" computing (i.e. Functions as a Service -- FaaS) and distributed computing principles targeting Internet of Things (IoT) applications.

The goal of CSPOT is to explore the interplay between application programming abstractions, runtime systems and operating systems in a tiered cloud setting.  The design presupposes that IoT sensors and actuators will communicate with computing elements at the "edge" of the network (e.g. edge clouds that can implement public cloud services near where data is gathered and actuation occurs).  Edge computing, in turn, may need to employ resources at a regional level (e.g. a private cloud) or more globally (e.g. in a public cloud).  

CSPOT attempts to layer a platform across these three tiers that supports a common set of low-level abstractions for programmers to use to construct applications.  The programming model that CSPOT supports is one akin to "Functions as a Service" in which control-flow is event driven.  Thus a CSPOT program consists of events triggered by functions applied to a distributed set of storage objects that are implemented as part of a single, common storage abstraction.

The initial implementation and its test applications use C as the programming language.  However, functions execute within Linux containers making it possible to employ a mixed-language programming approach.

# Current CSPOT Abstractions

The current implementation supports three primary programming abstractions:
* Wide-are Objects of Functions (WOOFs) -- Append-only storage objects capable of persisting data
* Handlers -- Functions that may be triggered by the platform when data is appended to a WOOF
* Namespaces -- Collections of WOOFs that share a common name prefix

The intention is to begin with a minimal set of abstractions and API semantics and to expand as needed.  Performance optimization, in particular, may drive modification and or expansion of the API semantics.

## Namespaces

Each namespace defines a flat space for storing WOOFs and handler code.  Each namespace is located on some host within the system.  While yet to be implemented, the intention is to implement access control between namespaces.  Initially, each namespace corresponds to a top level directory on a Linux host that contains related state (WOOFs and handler code).

## WOOFs

