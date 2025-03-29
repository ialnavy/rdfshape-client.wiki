<p align="right">29th March 2025, 8:44 PM</p>

# Introduction

In response to the ["Use typescript instead of plain javascript" issue](https://github.com/weso/rdfshape-client/issues/3), a preliminary version of RDFShape v2 is currently being developed. This new iteration of RDFShape will utilise React v19 and Material UI, benefiting of TSX language rather than the previously used JavaScript. Additionally, a YAML file is employed to externalise text strings.

# Current Progress

At present, the index ("/") and RDF data validation ("/rdfData") views have been created.

The index view is presented as follows:

<img src="https://github.com/user-attachments/assets/efa3532c-9d85-4fca-ad51-cbc808015ecf" width="640px">

The RDF data validation view features two forms: one for desktop views and another for mobile views. The appropriate view is displayed based on a pixel threshold value specified in the aforementioned YAML file. This view includes a fully functional RDF editor and currently performs queries "onChange" of the RDF editor, or any combo box, against a local instance of the RDFShape API, ensuring functionality, at least in theory.

RDF data validation view, desktop view:

<img src="https://github.com/user-attachments/assets/634c94b2-8fea-4bdf-ade9-e1d5265e7c6d" width="640px">

RDF data validation view, mobile view:

<img src="https://github.com/user-attachments/assets/8b7c571e-6666-49c0-943c-e09790aecf6f" width="440px"> <img src="https://github.com/user-attachments/assets/58ae4680-f359-44bb-bb7d-583717112756" width="390px">

# What's Next

This preliminary version will be deployed for testing and feedback from my Master's degree advisor. My next objective is to incorporate the [ShareYASHE functionality](https://digibuo.uniovi.es/dspace/handle/10651/69145), see the code in the [ShareYASHE repository](https://github.com/ialnavy/ShareYASHE). This will require deploying a MongoDB container alongside the RDFShape Client to enable real-time persistence and synchronisation of the CodeMirror editor's content.

# Link to Preliminary Version

You can access the preliminary version of RDFShape v2 at: [http://rdfshape-v2.sytes.net/](http://rdfshape-v2.sytes.net/); please ensure you are connected to the University of Oviedo's VPN.

# Steps to deploy

Before deploying the application, please ensure you clean the Docker environment using the following command:

`docker system prune --all --force --volumes`

Make sure the current directory contains a "rdfshape-client" folder with the contents of this repository (you may use the "tsx_cloned" branch), along with a "docker-compose.yml" file. Then, execute the following commands:

`docker build ./rdfshape-client/ -t ialnavy/rdfshape-client; docker compose up -d`

Note that the "docker-compose.yml" file is included in the repository, but it needs to be moved to the parent directory for proper deployment.
This deployment was tested using Ubuntu 24.04.2 LTS.