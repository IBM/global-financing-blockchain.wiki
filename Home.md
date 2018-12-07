# Short Name
Global Finance with Blockchain


# Short Description
Create a global finance blockchain application with IBM Blockchain Platform Extension for VS Code


# Offering Type
Emerging Technologies


# Description

The Global Finance application with Blockchain demonstrates tracking actions to an order by the different members on the network - Buyer, Seller, Provider, Shipper, Finance Company. These actions include creating the order once a Buyer creates it, next, as the Seller contacts a Provider for the items. The tracking continues with the Shipper as the items are delivered, and finally as payments are processed to the Seller by the Finance Company. This use case addresses disputes resolution and can be applied across industry verticals to resolve disputes. This use case is demonstrated through a Node.js smart contract and a Node.js web application.


# Author
* Raheel Zubairy


# Code
* https://github.com/IBM/global-financing-blockchain


# Overview
This code pattern demonstrates how a Node.js smart contract can be packaged using the IBM Blockchain Platform Extension for VS Code. Then using this extension, we can setup a local instance of Hyperledger Fabric network, on which we can install and instantiate the contract.  
Then we can develop a Node.js web application to interact with the network.  This application will demonstrate the Global Finance use case by creating different views for the members on the network.

When you have completed this code pattern, you will understand how to:

* Develop a Node.js smart contract
* Package and deploy the smart contract to a local instance of Hyperledger Fabric using IBM Blockchain Platform Extension for VS Code
* Develop a Node.js blockchain web application to interact with the deployed Fabric network

# Architecture

(In Readme)

# Flow
1. Developer can create and package the smart using Visual Code and IBM Blockchain Platform Extension for VS Code
2. The packaged contract can be deployed on a local instance of Hyperledger Fabric using the IBM Blockchain Platform Extension for VS Code
3. The Global Finance application interacts with the Hyperledger Fabric network through API calls using the fabric-network npm library.
4. The members of the network including the buyers, sellers, providers, shippers and the finance company, can update an order through the Global Finance application.  The admin can create new members and an option to pre-load with members.

# Included components
+ [IBM Blockchain Platform Extension for VS Code](https://marketplace.visualstudio.com/items?itemName=IBMBlockchain.ibm-blockchain-platform)
+ [Hyperledger Fabric v1.3](https://hyperledger-fabric.readthedocs.io)
+ [Visual Studio Code](https://code.visualstudio.com/download) Visual Studio Code is a code editor redefined and optimized for building and debugging modern web and cloud applications.

# Featured technologies
* Blockchain
* Node.js

# Blog(s)

Develop a Node.js blockchain application and smart contract with the IBM Blockchain Platform Extension for VS Code

-by Raheel Zubairy

The IBM Blockchain Platform Extension for VS Code makes it very easy to build and test your blockchain application for a Hyperledger Fabric network. Through the extension, a developer can start working on a Node.js smart contract and package the contract by choosing an option from the extension. Next with a few clicks, developer can bring up a local instance of a Fabric network on their machine. Then they can install and instantiate the smart contract on the network, again with a few clicks and input. All of this without leaving the Visual Studio code editor where the developer is writing the smart contract.

While working on the application which is interacting with the contract, a developer can update the ports on their network connection to the Fabric network created by the IBM Blockchain Platform Extension and directly run the application. This way a developer can  progress on developing a smart contract and testing it through an application, or work on a blockchain application while testing with a deployed smart contract. Thus really simplifying the process of creating blockchain projects for Hyperledger Fabric.

In this code pattern we develop a Node.js smart contract and web application for a Global Finance with blockchain use case. The members for this network include Buyer, Seller, Provider, Shipper and Financial Company. The application demonstrate how an order created by a Buyer, can be tracked as it is updated by the different members on the network.  The order is updated as it is purchased from a Seller, then the Seller can pick the Provider to get the items from. Next, the Provider will have the items shipped through a Shipper who can provide a delivery status as it is delivered to the Buyer. Once delivered and a payment is authorized by the Buyer, the Financial Company can process the payment.

This Global Finance application addresses dispute resolution and allows a member to directly update the status in such a scenario, so the disputed member can step in to resolve the dispute.  This use case can be applied to different industries for their financing of orders. Explore the smart contract and the application in this code pattern, and give it a run using the IBM Blockchain Platform Extension for VS Code.

# Related Links
* https://hyperledger.github.io/composer/latest/introduction/introduction.html
* https://hyperledger.github.io/composer/latest/api/api-doc-index
* https://www.ibm.com/blogs/blockchain/2018/03/getting-started-on-the-ibm-blockchain-platform-starter-plan/
* https://hyperledger-fabric.readthedocs.io/en/release-1.1/
