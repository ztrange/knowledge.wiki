# OSI Model

### From:
* https://en.wikipedia.org/wiki/OSI_model
* https://es.wikipedia.org/wiki/Modelo_OSI

The Open Systems Interconnection model. is usually referred to as the Open Systems Interconnection Reference Model, the OSI Reference Model, or simply the OSI model. It was published in 1984 by both the ISO, as standard ISO 7498, and the renamed CCITT (now called the Telecommunications Standardization Sector of the International Telecommunication Union or ITU-T) as standard X.200.

In this model, a networking system was divided into layers. Within each layer, one or more entities implement its functionality. Each entity interacted directly only with the layer immediately beneath it, and provided facilities for use by the layer above it.

Protocols enable an entity in one host to interact with a corresponding entity at the same layer in another host. Service definitions abstractly described the functionality provided to an (N)-layer by an (N-1) layer, where N was one of the seven layers of protocols operating in the local host.

The recommendation X.200 describes seven layers, labeled 1 to 7. Layer 1 is the lowest layer in this model.

7 Application 6 Presentation 5 Session: The application layer (HTTP)

5 Session (TLS)

4 Transport (TCP / UDP)

3 Network (IP)

2 Data link (MAC)

1 Physical (Ethernet, WiFi+WPA)

![OSI model wiht protocol examples](https://raw.githubusercontent.com/ztrange/knowledge/master/assets/osi.jpg)