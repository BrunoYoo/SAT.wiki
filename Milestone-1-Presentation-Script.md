------------------------------------------------------------------------------------------
Introduction / Project Plan (Overview)
------------------------------------------------------------------------------------------

Hello, Let me start the Team1 presentation of Milestone 1. 

At the top of the page, we have listed our understanding Milestone 1 approach

To summarize,
We understand that the customer wants a VoIP and video communication system that runs in a network environment utilizing user accounts, and they want stable and high-quality communication, even in limited bandwidth and unstable environments.

Based on this, we have derived requirements and ASRs, and made design decisions and various risks , and planned experiments to resolve these descisions and risks. 

And then we made an overall / initial architecture and a plan and role for each team members based on our decisions.

------------------------------------------------------------------------------------------
Architecture Drivers
------------------------------------------------------------------------------------------
Ok. First, I will talk about the how we derived the architecture driver.

In order to derive the requirements without omission, we analyzed the use-case based on the project description, we also used the method of assuming and drawing UI Workflow for User-stories. 

Then we derived 27 functional requirements, several design constraints, and 10 QAs.
QA requirements consist of 5 performance, 3 availability, and 2 modifiability items. 

We prioritized the items based on our understanding of the customer values and the technical difficulties for our team members, and we decided that 1 performance/2 availability QAs as ASRs. sine they are the most important items for determining the architecture 

We derived tactics and design decisions to satisfy these ASRs, and at the same time, we reviewed the risks, and we made some solutions and experiments to verify these decisions and risks.

------------------------------------------------------------------------------------------
ASR / Architectural Approach / Risk assessment / Experiments
------------------------------------------------------------------------------------------
I will explain in more detail about the ASRs and Risks we have derived, and our team's architecture approach.

**<1>**

First, in order to meet the performance requirements, the system should maintain call quality when network capacity reduced. 
we asked the following two questions. 

Can we use a star topology for efficient communication of multiple users within a limited bandwidth? 
Also, can we dynamically change the video quality considering the network bandwidth and the number of participants?

To answer the two questions, we made a experiment to find the correlation between network bandwidth and video quality. 
The purpose of this experiment is to keep  the communication quality (cut, distortion) by reducing the video resolution as the network bandwidth decreases. 
(we think the results of this experiment are considered a Manage work requests strategy for  performance requirements.)

**<2>**

Second, in order to meet the availability requirements that the system should maintain call quality if the amount of network jitter increases. we asked the following question. Is it possible to detect and change the receive buffer in the UDP receiver module for network jitter?
To answer the question, we have specified the experiment to check if the receiver can improve the network jitter problem using a jitter buffer. We expect to be able to adjust the proper jitter buffer  to reduce the network jitter. 

**<3>**

Third, in order to meet the availability requirements that the system should maintain call quality if the amount of packet drops.  we asked the following question. Can we  improve/recover the packet loss by detecting them and duplicating the packets that were previously received?
So we have specified the experiment to check if the receiver can improve the packet loss problem using duplication/reordering method. 

**<4>**

Finally, about Risks, most of our team members are currently don't have technical background and experience in VoIP System. In order to understand the relevant technology, we are doing in-depth discussions and studies. Also we are considering to use and integrate GSTreamer library for  development conveniences and shedule. 

As we explained we planned four different experiments to verify each of our design desicon for ASRs and technical risks. 
Under the assumption that we can prove these decisions risks through these experiments, we have established the project overall plan at this point.

------------------------------------------------------------------------------------------
Project Plan (Detail)
------------------------------------------------------------------------------------------

I will summarize our project plan.
Based on the our decisions, experiments, and studies to solve various risks,
We made a development plan for the System which is. 

- Windows Application with direct call and video conference functions utilizing user accounts,
- Optimizes development schedule using GStreamer open source,
- Uses star topology for video/audio transmission between media servers and clients
- Guarantees higher video call quality within limited bandwidth by changing the video quality according to the network situation,
- Quickly detect packet drops or jitter and recover them to minimizes the delay or lagging that the user can experiance. .


To do that. as you can see in the module view, 
We have divided the system basically into Client and Server, and divided the jobs into UX, Media and Session. 
Members role was divided into Media Module, Session Module, and UX instead of Server-client .In order to develop and integrate independently, 

We believe that our team's approach is clearly related to the Architecture driver, and we still have some open risk and we know we may have to change our strategy to meet ASR from the result of several experiments. 

That would be all of our team's Milestone 1  presentation. 
There is not enough time and there are many worries, but I would like to say that we are working hard to successfully complete the project.
we would like to welcome any questions or feedbacks now. 
Thank you Sir!





------------------------------------------------------------------------------------------
Appendix. 
------------------------------------------------------------------------------------------
<STAR vs Linear>

We still have significant concern of whether to use STAR Topology or Peer to Peer. 
We decided to use STAR Topology at the moment considering the consistent client behavior and better session management, and higher video resolution for more users within a limited bandwidth. Also Dan commented system should gurantee the maximum 10 participants. 

However, from an evaluation point of view, we will test with 4 people, and for the laptop's limited camera resolution, the peer-to-peer method may be a better choice. We believe this can be changed after we get the results of the experiment. 
