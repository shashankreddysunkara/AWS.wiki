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

[Image-Regions, AZs and Edge locations](https://img.storyblok.com/V-_igrwFyMWUD73jsarEgw8WldY=/840x0/filters:filters:format(jpeg)/f/39898/1501x851/e696b5198f/aws-cloudfront-storyblok-image-map.png)