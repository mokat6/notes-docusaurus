Root user  
then IAM  User, Group, Role, Policy  
Don't use Root account. Use IAM account.  


# Networking
Mainly VPC  
I am learning aws VPC. I see some charts talking about public subnet, private subnet. ...  
I am noob when it comes to networking. How much of networking do I need to know to fully understand VPC? and what else do I need to know?  

 He says public subnmet 10.10.0.0/24
 private subnet  10.10.10.0/24
 private subnet  10.10.20.0/24
 What does it all mean?


 he calls it network architecture

 he talks about route tables... no idea what those are...

 we create a vpc, then also internet gateway  
 attach the new internet gateway to the vpc  

 Then we created 6 subnets inside the VPC  
used this cider range 10.10.1.0/24  ... whatever that means...

Then we created route table, 0.0.0.0/0  target internet gateway, the one we created before  
Then saved associations with two public subnets that we had created..   

Then created a route table and added 2 private ecs subnets  
Then created a route table and added 2 private db subnets  

Then we created a NAT gateway


And there's so many more options that we didn't touch that are available in the VPC dashboard sidebar.


We did this all in the gui (website), but I imagine real people would do all this via terraform?  

