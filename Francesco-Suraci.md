Welcome to the Tibco wiki!


I'm Francesco Suraci and I developed some projects for all developers that work with Tibco's product (Business Works, Business Studio, Designer...).

**---  Tibco Utilities  ---**

Tibco Utilities contains a plugin with 2 new palettes:

- GetToken
- IpFilter

![](https://i.postimg.cc/k4bqYqTw/Cattura.png)


**- GetToken -** 

is useful to get the authentication token and then connect to the server and make the calls.
 
It also manages retries, in order to make more calls in case of failure of the previous call.

Input Values:

![](https://i.postimg.cc/FR4N6ww4/tok.png)


**- IpFilter -** 

is useful to check the IP address that is making the call and check if it is on the white list of allowed and valid IPs.
This is to prevent calls from unknown or invalid external IP addresses.


![](https://i.postimg.cc/k5tWstPH/ip.png)

***

**Link al repository** --> [Tibco Utilities](https://github.com/surfra/Tibco)

**How to install**  --> [Tibco Install Plugins](https://docs.tibco.com/pub/bwpdk/6.0.0/doc/html/GUID-0FB70A84-DBF6-4EE6-A6C8-28AC5E4FF1FF.html)

**NOTES**

There are 2 versions, one is for Tibco Cloud Edition and th other is for Tibco Business Works no Cloud.

If have any issues,copy *.jar commons files into C:\<your Tibco Home>\tibcojre64\1.8.0\lib\ext

