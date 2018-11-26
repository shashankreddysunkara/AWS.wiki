# **Region** 
***
It is a geographic location.

# **Availability Zone**
***
It is a Data Center.

# **Edge Location**
***
It is an endpoint for AWS which is used for caching content. Typically, it consists of CloudFront (Amazon implementation of Content Delivery Network (CDN)).

## _**Note**_
***
1. Regions will have AZs
2. **No.of Edge Locations > No.of Availability Zones > No.of Regions**
3. In general, Region will have 1-5 AZs. But, **for production purposes region should have at least 2 AZs**. 
4. AZs (57 present and 15 more coming) exists inside Regions (19 present and 5 more coming). Edge locations (~96) exists 
   all around the world.
5. Az is 1 or more discrete Datacenters.

![Regions, Edge locations and AZs](https://www.google.com/url?sa=i&source=images&cd=&cad=rja&uact=8&ved=2ahUKEwjdv_rpgvPeAhXIyVMKHbKBCMQQjRx6BAgBEAU&url=https%3A%2F%2Fwww.storyblok.com%2Fdocs%2Fcontent-and-asset-cdn&psig=AOvVaw1xtILF_ZXogDJQO9XIT-eU&ust=1543354688888383)