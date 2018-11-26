# **Region** 
***
It is a geographic location.

# **Availability Zone**
***
It is a Data Center.

# **Edge Location**
***
It is an endpoint for AWS which is used for caching content. Typically, it consists of CloudFront and Amazon's Content Delivery Network (CDN).

## _**Note**_
***
1. Regions will have AZs
2. **No.of Edge Locations > No.of Availability Zones > No.of Regions**
3. In general, Region will have 1-5 AZs. But, **for production purposes region should have at least 2 AZs**. 
4. AZs (57 present and 15 more coming) exists inside Regions (19 present and 5 more coming). Edge locations (~96) exists 
   all around the world.
5. Az is 1 or more discrete Data centers.

