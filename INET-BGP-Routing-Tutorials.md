\section{BGP Tutorials}
\label{bgp_tutorials}
The following text contains multiple font-families to help the reader better distinguish between different names and identifiers. Router identifiers and names of the messages are written in the \texttt{monospace} font while identifiers of FSM states are written in \textit{italic} font.

\subsection{Establishing Peering}
The main goal of this tutorial is to showcase the process of establishing peering between BGP-enabled routers and to also demonstrate how BGP and the underlying TCP deal with configuration errors.

\begin{table}[]
\begin{tabular}{|cc|}
\hline
\multicolumn{2}{|c|}{tutorials/bgp/1/1}         \\ \hline
\multicolumn{1}{|c|}{Cisco files:}   & /cisco   \\ \hline
\multicolumn{1}{|c|}{OMNeT++ files:} & /omnet++ \\ \hline
\end{tabular}
\end{table}

\subsubsection{Topology}
To showcase how BGP is establishing peering with its neighbours, we need just two BGP-enabled routers and a single link connecting them, on which we can observe exchanged messages. This topology, together with the address scheme, AS, and interface identifiers, is shown in Figure \ref{fig:bgp_topology_1}.
\begin{figure}
    \centering
    \includegraphics[scale=0.7]{obrazky-figures/tut_bgp_1_topology.png}
    \caption{BGP Topology 1 - Establishing Peering}
    \label{fig:bgp_topology_1}
\end{figure}



\subsubsection{1 - Valid Configuration}
In this first case, the both BGP routers have a valid configuration, in regards to information shown in Figure \ref{fig:bgp_topology_1}. Sequence diagram of the captured traffic is shown in Figure \ref{fig:tut_bgp_1_seq}. If both routers are started in the same time in the simulation, the resulting traffic is exactly mirrored by both nodes. Even though communication in such case is still technically valid, its unreproducible with real Cisco devices or their images with emulator. To create a more comparable and realistic scenario, router \texttt{R2} start is delayed by \texttt{0.5} seconds. 

The captured traffic in the simulation and on the referential topology is directly comparable. Both order of the messages (except for the \texttt{OPEN} messages) and their contents is the same.

\begin{figure}
    \centering
    \includegraphics{obrazky-figures/tut_bgp_1_seq.pdf}
    \caption{Sequence diagram of the captured communication between router \texttt{1\_R1} and \texttt{1\_R2}. All TCP segments without any application data (i.e., TCP Acknowledgements) or retransmissions are disregarded after the three-way handshake is complete.}
    \label{fig:tut_bgp_1_seq}
\end{figure}


The first thing we can observe is the ARP/NDP traffic as both routers are trying to find MAC address of the neighbour. Information about peer's specific MAC address is necessary as all messages are sent as unicast. In contrast with some IGP protocols like EIGRP or OSPF which use multicast for neighbour discovery and thus do not require information about each other specific MAC addresses. TCP handshake follows a successful mathing of IP address to MAC address. It takes form of three consecutive segments: \texttt{SYN, SYN+ACK, ACK}. The initiating party, \texttt{R2} in this case, sends a TCP segment containing its \textit{Sequence Number} together with a \texttt{SYN} flag to initiate the handshake. R2's BGP FSM for router R1 transfers from \textit{IDLE} state to \textit{CONNECT} state.

The receiving party, \texttt{R1}, responds with a segments containing its own \textit{Sequence Number} together with the received \textit{Sequence Number} increased by one in the \textit{Acknowledgement Number} field. This message is accompanied with two flags: \texttt{SYN} and \texttt{ACK}. R1's BGP FSM for router R2 transfers from \textit{IDLE} state to \textit{CONNECT} state.

As a last step, the receiving party of this segment, \texttt{R2}, acknowledges this message with its own message. It contains the \textit{Sequence Number} as received in the previous message in the \textit{Acknowledgement Number} field. To reflect the fact that the previous message was received, the generated message also contains the received \textit{Sequence Number} increased by one in the \textit{Acknowledgement Number} field. This message contains flag \texttt{ACK}. R2's BGP FSM for router R1 can now transfer from \textit{CONNECT} state to \textit{OPENSENT} state.

When this last message is sent by \texttt{R2}, the reliable TCP transport channel is regarded as open and functional by any application layer protocol, BGP in this case. On the other hand, \texttt{R1} needs to wait for the last \texttt{ACK} message. When this happens, R1's BGP FSM for router R2 can now transfer from \textit{CONNECT} state to \textit{OPENSENT} state.

What essentially happened was that each TCP participating party informed the other party of the randomly generated \textit{Sequence Number}, that will be used as the initial value of counting transmitted application layer bytes. Each reliably transmitted message with new application layer data will require a receipt of the TCP segment containing \textit{Acknowledgement Number} increased by the number of transmitted application layer bytes to be considered delivered.

As for the BGP communication, in this case router \texttt{R2}'s BGP FSM for \texttt{R1} enters the \textit{OPENSENT} state first, and it also sends the \texttt{OPEN} message first. After which it  awaits R1's \texttt{OPEN} message. \texttt{R2} also creates its \texttt{OPEN} message as its BGP FSM for \texttt{R2} entered \textit{OPENSENT} state. The fact that incoming \texttt{R1}'s \texttt{OPEN} message was received before the outgoing \texttt{OPEN} message was created does not cause any errors since this case is specifically handled in the unsimplified version of the BGP Peer FSM found in RFC and, as for the simplified version found in other literature, router \texttt{R1} already entered \textit{OPENSENT} state after processing the last \texttt{TCP ACK} message. After both routers receive each other \texttt{OPEN} messages, they both acknowledge it by sending \texttt{KEEPALIVE} message and transfer BGP FSM for the counterparty to \textit{OPENCONFIRM} state. When routers receive each others \texttt{KEEPALIVE} message, their BGP FSM for the neighbour transfer to the \textit{ESTABLISHED} state. BGP routers are now able to advertise routes though the means of \texttt{UPDATE} messages.

\subsubsection{2 - Invalid IP Configuration}
One common way of BGP misconfiguration could be to assign a BGP process with neighbour with an incorrect IP address. In this case, BGP process of router \texttt{R2} was configured with a non-existing BGP neighbour \texttt{10.0.0.10} while the BGP process of \texttt{R1} was left in an unchanged configuration with neighbour \texttt{10.0.0.2}. All other aspects were left unchanged.


In the case of Cisco implementation, the communication in this case fails on the three-way handshake during the initialisation of reliable transport channel. While router \texttt{R1} initiates the three-way handshake with its \texttt{SYN} segment, router \texttt{R2} responds with TCP segment containing \texttt{RST} and \texttt{ACK}. It signalizes that it received the message with \texttt{ACK} flag and \texttt{Acknowledgement Number}, but since it is expecting a different source address (i.e., \texttt{10.0.0.1}), it is resetting the connection with \texttt{RST} flag. These two messages are repeating every roughly 10 seconds. The BGP FSM state for neighbour \texttt{R2} oscillates between \textit{ACTIVE} state, as it tries to connect, and \textit{IDLE} state as \texttt{RST} segments are received. \texttt{R1}, on the other hand, is not generating \texttt{SYN} segments to establish connection with neighbour \texttt{10.0.0.10} is it lacking information about L2 MAC-address of the destination. Even if ARP table entry with \texttt{R1}'s MAC address is provided as a \texttt{10.0.0.10}'s MAC address, \texttt{R1} never processes such a message and routes it back onto the same link towards \texttt{R2} instead. TTL of such message is quickly exceeded.

However, the communication in OMNeT++ is slightly different. Because of the limits of INET TCP model, source IP address of the incoming connection (i.e., received \texttt{SYN}) cannot be verified for matching the localy configured peer and thus the connection is always accepted. After context of the non-initiating node switches to the BGP process, it verifies if the IP address on the other side of the the TCP connection corresponds with the locally configures one and if it does not match, then it resets the listening socket. Since the implementation of the BGP peer FSM in the simulation is slightly different then the one implemented on Cisco devices, the state of the peering oscilates between \textit{IDLE}, \textit{CONNECT} and \textit{ACTIVE} states. This variency of the implementation is explicitly mentioned in the RFC (Section 8, BGP Finite State Machine) as it states: "The data structures and FSM described in this document are conceptual and do not have to be implemented precisely as described here".

In either scenario, BGP peer FSM does not reach the \texttt{ESTABLISHED} state and thus the routing information is not exchanged.

\subsubsection{3 - Invalid AS Configuration}
Another common instance of BGP misconfiguration is assigning a neighbour with incorrect AS identifier. What could essentially happen is that one neighbour could view the peering as iBGP while the counterparty would view the peering as eBGP. In such case, the BGP would not function properly as the two types of peering are far from being equivalent. To this end, \texttt{OPEN} message contains a field to advertise the local AS number which can be verified for the expected locally configured AS value for that specific peer by the recipient. If the received AS identifier is not as expected, \texttt{NOTIFICATION} message carrying \textit{Bad Peer AS} error code is generated. The peering, as well as the TCP transport channel are subsequently reset. As TCP closes, it generates \texttt{FIN, PSH, ACK} segments to indicate that no additional application data will be sent from their side (\texttt{FIN}) and to notify the application, BGP in this case, immediately (\texttt{PSH}). As the connection is reset, the routers will eventually try to establish the peering again. BGP peer FSM on both sides goes from the initial \textit{IDLE} state though most of the state to eventually reach \textit{OPENSENT} or \textit{OPENCONFIRM} state before going back to the \textit{IDLE} state. 

Since \texttt{ESTABLISHED} state is not reached by either party, no routing information is exchanged.

\subsection{Network Command}
The network command is currently the only implemented way to directly inject routes into the local BGP process. Such injected routes may be advertised to configured BGP peers. Network command, unlike other techniques mentioned in the following paragraph, provides precise control over the advertised routes as each network command represents exactly one BGP route. 

Another theoretical and not yet implemented way of locally injecting routes into the BGP process may be accomplished with some flavour or form of route redistribution. In contrast to the \texttt{network} command, redistribution usually involves a vector of routes that is created from the routing table and only includes routes from a specified source. The source may specify only directly connected routes, statically configured routes, or even routes learnt through a specific IGP protocol. This vector of routes is inserted into the local BGP route database (i.e., BGP table or its equivalent), and individual routes may be advertised to BGP peers.

In order for any prefix entered via the network command to be advertised to locally configured BGP peers, it has to match the following criteria: 
\begin{enumerate}
    \item prefix and its mask must exactly match any entry in the local routing table;
    \item next-hop of the previously mentioned entry must be resolvable (the ability to be resolved of individual routing table entries is not enforced in the simulation). 
\end{enumerate}

If the next-hop found in the routing table through the exact match implies that the route is directly connected (i.e., is equal to \texttt{0.0.0.0}), it is replaced by a local BGP peering source (i.e., IP address of the interface which the BGP uses a source for the connection for each peer). Otherwise, the next-hop is copied and used as route's default next-hop attribute.

The network command is composed of two parts: \texttt{address} and \texttt{mask}. Together, they represent a specific destination network, and from the context of BGP, such specified network should be advertised to configured peers.

\begin{lstlisting}[basicstyle=\ttfamily\small]
<Network address="1.1.1.1" mask="255.255.255.255"/>
\end{lstlisting}

To understand to what end is the \texttt{network} command used precisely, one must first know how BGP keeps track of its routes. There are four main structures for tracking BGP routes:
\begin{itemize}
    \item \texttt{Routing table} - stores information about reachable networks, their prefixes, next-hop addresses, output interfaces, and their metric. It initially contains all destination available through any local interface and be extended with static (locally configured) or dynamic (learnt via some dynamic routing protocol) routes. 
    \item \texttt{Advertise List} - stores all prefixes configured by the \texttt{network} command. There are only two rules that each route must obey in order to be placed in this list:
    \begin{enumerate}[label=\alph*)]
        \item entry must be a valid IPv4/IPv6 address; and
        \item entry has to be unique.
    \end{enumerate}
    The prefixes contained in this list do not necessarily have to be advertised to BGP peers. This structure only reflects the content of the configuration \texttt{.xml} file, so that when the BGP process for whatever reason needs to access the configured prefixes, it does not have to parse the input file and uses this list instead. 
    \item \texttt{BGP table} - stores all routes received through BGP and all routes from \texttt{Advertise List} that exactly match any entry in the local \texttt{Routing table}. A presence of a route in the BGP table does not imply that it is advertised to BGP peers, however, every route advertised through BGP must be present in this table.
    \item \texttt{BGP routing table} - stores only the best route to each destination as a single destination can be available with multiple routes. Routes are evaluated according to the local policies, and only the routes in this table may be advertised to BGP peers. Locally configured routes, (i.e., configured by the \texttt{network} command under this specific router) are always advertised to all BGP peers. However, there are some constraints placed by the BGP standard that prohibit the advertisement of certain routes learnt through BGP from other peers depending on the type of BGP session it was learnt by.
\end{itemize}

\subsubsection{Topology}
To showcase the aforementioned behaviour, we need just a single router \texttt{R1}. This router is configured according to the Figure \ref{fig:tut_bgp_2_topology.png}: it has two loopback (logical/virtual) interfaces \texttt{lo0} and \texttt{lo1} and a static route for the prefix \texttt{3.0.0.0/8}.
\begin{figure}
    \centering
    \includegraphics[scale=0.7]{obrazky-figures/tut_bgp_2_topology.png}
    \caption{BGP Topology 2 - \texttt{network} command}
    \label{fig:tut_bgp_2_topology.png}
\end{figure}
