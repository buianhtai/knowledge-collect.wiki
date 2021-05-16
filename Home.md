Welcome to the knowledge-collect wiki!
Answers to real interview questions of ``Supper'' microservices/distributed large companies
Microservices/distributed FAQ
Why a gateway?
Do you know any common gateway systems?
What are the current limiting algorithms?
Fixed window counter algorithm
Sliding window counter algorithm
Leaky bucket algorithm
Token bucket algorithm
Why do we need a distributed id?
What are the distributed id generation strategies?
Do you know RPC?
Microservices/distributed FAQ
hi! It’s been a long time since I updated it. Today, I will share some common interview questions about microservices/distribution. However, these questions are for fresh graduates and should be more in-depth for more senior job seekers. The questions are all from the real experience of the big factory in 2020!

Don’t worry if you don’t understand this article if you haven’t learned about distributed/microservices. The content is all in the vernacular. It’s very easy to understand. It will show you a quick overview of distributed/microservices.

Overview (see how many questions you can answer):

Why a gateway?
Do you know any common gateway systems?
What are the current limiting algorithms?
Why do we need a distributed id?
What are the distributed id generation strategies?
Do you know RPC?
What are the common RPC frameworks?
If you let you design your own RPC framework, how would you design it?
Dubbo understand?
What load balancing strategies does Dubbo provide?
Talk about your understanding and knowledge of the microservices field!
Why a gateway?
The next system of microservices is split into multiple services, but functions such as security authentication, flow control, logging, and monitoring are required for each service. If there is no gateway, we need to implement it in each service separately. Let us do a lot of repetitive things and do not have a global view to manage these functions in a unified way.

To sum up: In general, gateways generally provide functions such as request forwarding, security authentication (identity/authority authentication), flow control, load balancing, disaster recovery, logging, and monitoring.

The above introduced so many functions. In fact, the gateway mainly does one thing: request filtering . Permission verification and flow control can all be implemented through filters, and request transfer is also implemented through filters.

Do you know any common gateway systems?
The open source API gateway systems that I know often used at present are:

Kong
Netflix zuul
The source of the picture below: https://www.stackshare.io/stackups/kong-vs-zuul .

Kong vs Netflix zuul

Kong vs Netflix zuul
It can be seen that whether it is community activity or number of stars, Kong is slightly better. In general, Kong is more powerful and simple to use than Zuul. Kong is based on Openresty and Zuul is based on Java.

OpenResty (also known as ngx_openresty) is a full-featured web application server. It packs the standard Nginx core, many commonly used third-party modules, and most of their dependencies.

By combining many well-designed Nginx modules, OpenResty effectively transforms the Nginx server into a powerful web application server. Based on it, developers can use the Lua programming language to script the Nginx core and various existing Nginx C modules. Build extremely high-performance Web applications that can handle more than 10,000 concurrent requests. ——OpenResty

In addition, Kong also provides a plug-in mechanism to extend its functions.

For example, enable the Zipkin plugin on the service

$ curl -X POST http://kong:8001/services/{service}/plugins \
    --data "name=zipkin"  \
    --data "config.http_endpoint=http://your.zipkin.collector:9411/api/v2/spans" \
    --data "config.sample_ratio=0.001"
ps: I haven't discussed it too deeply here. If you need to understand it in depth, you can check the relevant information yourself.

What are the current limiting algorithms?
Briefly introduce 4 kinds of current limiting algorithms that are very well understood and easy to implement!

The picture below was not drawn by Guide himself! The picture comes from an InfoQ article "Distributed Service Current Limiting Practical Combat, I Have Lined Up the Pit for You" .

Fixed window counter algorithm
Specify the number of requests that we process per unit of time. For example, we stipulate that one of our interfaces can only be accessed 10 times a minute. The fixed window counter algorithm can be implemented as follows: Given a variable counter to record the number of requests processed, when a request is processed within 1 minute, counter+1, within 1 minute if counter=100, subsequent requests will be Will be rejected all. After 1 minute is over, return the counter to 0 and restart counting (ps: As long as one period has passed, the counter will return to 0).

This current-limiting algorithm cannot guarantee the current-limiting rate, and therefore cannot guarantee a sudden surge in traffic. For example, if we restrict an interface to only 10 times a minute, one request is not received in the first half minute, and 10 requests are received in the second half minute.

Fixed window counter algorithm

Fixed window counter algorithm
Sliding window counter algorithm
It is an upgraded version of the fixed window counter algorithm. The optimization of the sliding window counter algorithm compared to the fixed window counter algorithm is that it divides the time into a certain proportion. For example, our excuse to limit the flow of processing 60 requests per minute, we can divide 1 minute into 60 windows. Move every 1 second, each window can only process requests not greater than 60 (number of requests)/60 (number of windows) per second. If the sum of the request counts of the current window exceeds the limit, no other requests will be processed .

Obviously: the more grids of the sliding window are divided, the smoother the scrolling of the sliding window, and the more accurate the current limit statistics.

Sliding window counter algorithm

Sliding window counter algorithm
Leaky bucket algorithm
We can compare the action of sending a request to pouring water into a bucket, and the process of processing a request can be compared to a leaking bucket. We flow water into the bucket at any rate, and water out at a certain rate. When the water exceeds the bucket flow rate, it is discarded, because the bucket capacity is constant, ensuring the overall rate. If you want to implement this algorithm, it is also very simple. Prepare a queue to store requests, and then we will take requests from the queue to execute them regularly.

Leaky bucket algorithm

Leaky bucket algorithm
Token bucket algorithm
The token bucket algorithm is also relatively simple. Like the leaky bucket algorithm, our protagonist is still the bucket (this current-limiting algorithm and bucket can't make it through). But now the bucket is filled with tokens. Before the request is processed, a token needs to be obtained. After the request is processed, the token is discarded (deleted). We add tokens to the bucket at a certain rate according to the current limit.

Token bucket algorithm

Token bucket algorithm
Why do we need a distributed id?
This part comes from: Summary of Distributed ID Generation Scheme

ID is the only identification of data. The traditional method is to use UUID and self-incrementing ID of the database. In Internet companies, most companies use Mysql, and because they need transaction support, they usually use Innodb storage engine, UUID It is too long and disorderly, so it is not suitable for Innodb as the primary key. Self-incrementing ID is more appropriate. However, with the development of the company’s business, the amount of data will become larger and larger, and the data needs to be divided into tables. , The data in each table will be incremented at its own pace, and ID conflicts are likely to occur. At this time, a separate mechanism is needed to generate a unique ID. The generated ID can also be called a distributed ID or a global ID .

What are the distributed id generation strategies?
For detailed interpretation, please see: Summary of Distributed ID Generation Scheme