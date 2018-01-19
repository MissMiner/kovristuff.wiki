This document’s version is 0.1 Alpha. Created by CryptoVirus on Jan 19, 2018.

# Kovri boot sequence

In this guide I will present the Kovri boot sequence. That is, what happens when Kovri is launched from the command line with the command ./kovri [params].

The guide goes into some detail, but is not a line-by-line representation of the boot sequence. If you are interested in the specific details, you should read the source code which is available [here](https://github.com/monero-project/kovri).

This list goes in the order of which Kovri boots up. Here we go.

## 1. Create and initialize the core and client parts of Kovri
When Kovri is launched with command line argument, the program takes the given arguments (if any) and parses them with app::DaemonSingleton class’s configure method. This is the first thing Kovri does as the configure method is called directly from main.cc file’s main function. The configure method creates an instance of Kovri core (class core::Instance) with the earlier given parameters as arguments.

A unique pointer called m_Client will hold the instance of Kovri client (client::Instance), which is constructed with the earlier created Kovri core::Instance.

After creating the instances of the Kovri core and client, the PID file is constructed and a call to m_Client→Initialize(); is made. This initializing method will call m_core.Initialize(); and after that initializes the http and socks proxies. In addition, the I2PControl mechanism is also initialized.

Last thing the initialize method does is the setting up of client and server tunnels by calling SetupTunnels method.

## 2. Start Kovri and the associated threads
Starting of the Kovri daemon (either in daemon mode or in normal mode) consists of three different phases. As Kovri is starting its core here, it need to start the NetDb, Transports, and Tunnels sub-systems. All of these three parts of Kovri (and of I2P) are described briefly below.

### NetDb (Network Database, core/router/net_db/impl.cc)
NetDb is a distributed database which contains RouterInformation objects (RI). RIs are used by the local Kovri instance to access other routers on the distributed Kovri network. RIs contain two types of structs and they are of type Introducer and Address. // TODO: explain these briefly(CryptoVirus)

NetDb is started by first calling m_core.start() method which then calls core::Instance::Start() method. That start method in turn calls NetDb::Start() and the code execution goes further to NetDb::Load(), which creates the NetDb as a directory structure (database to be implemented) if it does not exist.

After that the RIs are loaded from the Kovri’s data directory (usually ~/.kovri/core/network_database/). Because in the first start, Kovri does not know where to connect, it has a functionality called reseeding. This is a way to connect to reputable and stable RI publishers over the clearnet to get the first RIs to NetDb.

After the Load() has finished, NetDb calls its run() method to run the thread while the program is executing. The thread does the following things:

**1)** Looks for new messages (I2NPMessage struct) and acts on them. These are messages which pass through the router you are running.
**2)** Stores data to the NetDb database according to the message it receives

**case: I2NPDatabaseStore**
The messages can be replied to via our database or replied directly via outbound tunnel. If your router is a floodfill router, then to-be-replied messages are flooded to the network. If we are dealing with a LeaseSet message, then we add the corresponding LeaseSets.

**case: I2NPDatabaseSearchReply**
TODO

**case: I2NPDatabaseLookup**
TODO

Then the thread builds tunnels, saves routers, manages leasesets and validates subscriptions on every iteration of the run method. It also publishes the router info to floodfill and builds exploratory tunnels to find more peers.
After the thread has fully started, NetDb does the reseeding if it does not have enough routers to access. Reseeding is currently done from one of the below URLs at random:

    const std::vector<std::string> m_Hosts = { 
    "https://download.xxlspeed.com/",  // Requires SNI
    "https://i2p.mooo.com/netDb/",
    "https://i2pseed.creativecowpat.net:8443/",
    "https://netdb.i2p2.no/",  // Requires SNI
    "https://reseed.i2p-projekt.de/",
    "https://reseed.onion.im/",
    // Note: for "Let's Encrypt" certs,
    // we currently require DST Root CA X3 (not ISRG Root X1)
    "https://i2p-0.manas.ca:8443/",
    "https://i2p.manas.ca:8443/",
    "https://i2p.novg.net/",
    "https://reseed.atomike.ninja/",  // Requires SNI
    "https://reseed.memcpy.io/",  // Requires SNI
    };


## Transports start
This sub-system consists of two protocols and they are the SSU and the NTCP. SSU is encrypted UDP and NTCP is encrypted TCP. They form (alone or together) a point-to-point communication channel between two Kovri routers. This channels encrypt traffic at the transport layer; unidirectional, virtual tunnels are built on them to pass messages to other routers on the Kovri network.

The start of this thread just makes first a NTCP server if settings are in that state and then the server just listens. (TODO: CLARIFY/FIX)

## Tunnels start
These virtual tunnels are the medium on the channels (Transports) which they operate. Tunnels are unidirectional and messages can be sent through them to other routers on the Kovri network.

The tunnel thread handles the messages which the transport layer structure delivers.

## 3. Start Kovri
Now it’s time to start Kovri. First HttpProxy and SocksProxy are started for the client instance. Then client’s and server’s tunnels are started and finally Kovri starts the I2PControlService and AddressBook application to keep track of human-readable domain names.

## 4. It’s running!
It is running now. Remember, Kovri is just in its pre-Alpha stage so it does not really do much yet. Please contribute to the project to make this project move forward. It is actively already developed but any help is really appreciated.
