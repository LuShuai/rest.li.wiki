<table>
  <tbody>
    <tr>
      <th>
        <p>Property Name</p>
      </th>
      <th>
        <p>Description</p>
      </th>
      <th>
        <p>Example</p>
      </th>
      <th>
        <p>Type</p>
      </th>
      <th>
        <p>Notes</p>
      </th>
    </tr>
    <tr>
      <td>
        <p>getTimeout</p>
      </td>
      <td>
        <p>Timeout, in ms, to get a connection from the pool or create one</p>
      </td>
      <td>
        <p>10000</p>
      </td>
      <td>
        <p>Service Properties</p>
      </td>
      <td>
        <p>Same as requestTimeout (use http.requestTimeout instead). We are deprecating this key.</p>
      </td>
    </tr>
    <tr>
      <td>
        <p>poolSize</p>
      </td>
      <td>
        <p>Maximum size of the underlying HTTP connection pool</p>
      </td>
      <td>
        <p>10</p>
      </td>
      <td>
        <p>Service Properties</p>
      </td>
      <td>
        <p>deprecated see http.poolSize</p>
      </td>
    </tr>
    <tr>
      <td>
        <p>requestTimeout</p>
      </td>
      <td>
        <p>Timeout, in ms, to get a connection from the pool or create one</p>
      </td>
      <td>
        <p>10000</p>
      </td>
      <td>
        <p>Service Properties</p>
      </td>
      <td>
        <p>deprecated see http.requestTimeout</p>
      </td>
    </tr>
    <tr>
      <td>
        <p>idleTimeout</p>
      </td>
      <td>
        <p>Interval after which idle connections will be automatically closed</p>
      </td>
      <td>
        <p>10000</p>
      </td>
      <td>
        <p>Service Properties</p>
      </td>
      <td>
        <p>deprecated see http.idleTimeout</p>
      </td>
    </tr>
    <tr>
      <td>
        <p>shutdownTimeout</p>
      </td>
      <td>
        <p>Timeout, in ms, the client should wait after shutdown is initiated before terminating outstanding requests</p>
      </td>
      <td>
        <p>10000</p>
      </td>
      <td>
        <p>Service Properties</p>
      </td>
      <td>
        <p>deprecated see http.shutdownTimeout</p>
      </td>
    </tr>
    <tr>
      <td>
        <p>maxResponseSize</p>
      </td>
      <td>
        <p>Maximum response size that the client can process</p>
      </td>
      <td>
        <p>10000</p>
      </td>
      <td>
        <p>Service Properties</p>
      </td>
      <td>
        <p>deprecated see http.maxResponseSize</p>
      </td>
    </tr>
    <tr>
      <td>
        <p>http.queryPostThreshold</p>
      </td>
      <td>
        <p>The max length of a URL before we convert GET into POST. </p>
      </td>
      <td>
        <p>500</p>
      </td>
      <td>
        <p>Service Properties</p>
      </td>
      <td>
        <p>One example: LIAR LIFE may query a service while passing 10000 member ids. Instead of doing a GET request with thousands of memberIds, we will convert the request to use POST. Default is Integer.MAX_VALUE (a.k.a not enabled). See note in the D2 FAQ on recommendations on how to set this in conjunction with your jetty headerBufferSize. client overrideable.</p>
      </td>
    </tr>
    <tr>
      <td>
        <p>http.poolSize</p>
      </td>
      <td>
        <p>Maximum size of the underlying HTTP connection pool</p>
      </td>
      <td>
        <p>10</p>
      </td>
      <td>
        <p>Service Properties</p>
      </td>
      <td>
        <p>client overrideable.</p>
      </td>
    </tr>
    <tr>
      <td>
        <p>http.requestTimeout</p>
      </td>
      <td>
        <p>Timeout, in ms, to: get a connection from the pool or create one, send the request, and receive a response (if applicable).</p>
      </td>
      <td>
        <p>10000</p>
      </td>
      <td>
        <p>Service Properties</p>
      </td>
      <td>
        <p>default is 10 seconds. This property specifies the highest latency call that it will accept; requests that take longer than this will fail in order to protect the server side by causing errors on the client side. The value should be set to the highest value that the server side wants its clients to send. It is not meant to be used as a mechanism to meet SLA requirements, thus any override cannot specify a requestTimeout lower than what the service sets, if the service allows client side overrides. client overrideable.</p>
      </td>
    </tr>
    <tr>
      <td>
        <p>http.idleTimeout</p>
      </td>
      <td>
        <p>Interval after which idle connections will be automatically closed</p>
      </td>
      <td>
        <p>30000</p>
      </td>
      <td>
        <p>Service Properties</p>
      </td>
      <td>
        <p>client overrideable.</p>
      </td>
    </tr>
    <tr>
      <td>
        <p>http.shutdownTimeout</p>
      </td>
      <td>
        <p>Timeout, in ms, the client should wait after shutdown is initiated before terminating outstanding requests</p>
      </td>
      <td>
        <p>10000</p>
      </td>
      <td>
        <p>Service Properties</p>
      </td>
      <td>
        <p>client overrideable.</p>
      </td>
    </tr>
    <tr>
      <td>
        <p>http.maxResponseSize</p>
      </td>
      <td>
        <p>Maximum response size that the client can process</p>
      </td>
      <td>
        <p>10000</p>
      </td>
      <td>
        <p>Service Properties</p>
      </td>
      <td>
        <p>default is 1 MB. client overrideable.</p>
      </td>
    </tr>
    <tr>
      <td>
        <p>loadBalancerStrategyName</p>
      </td>
      <td>
        <p>Name for load balancer strategy</p>
      </td>
      <td>
        <p>degrader</p>
      </td>
      <td>
        <p>LoadBalancer Properties</p>
      </td>
      <td>
        <p>default is degrader</p>
      </td>
    </tr>
    <tr>
      <td>
        <p>loadBalancerStrategyList</p>
      </td>
      <td>
        <p>List of Strategy that you want to use in your LoadBalancer.</p>
      </td>
      <td>
        <p>&lt;property name="d2.defaultLiarLoadBalancerStrategyList"&gt; <br class="atl-forced-newline"/>       &lt;list&gt; <br class="atl-forced-newline"/>          &lt;value&gt;degraderV2&lt;/value&gt; <br class="atl-forced-newline"/>          &lt;value&gt;degrader&lt;/value&gt; <br class="atl-forced-newline"/>       &lt;/list&gt; <br class="atl-forced-newline"/> &lt;/property&gt;</p>
      </td>
      <td>
        <p>LoadBalancer Properties</p>
      </td>
      <td>
        <p>default is <br class="atl-forced-newline"/> &lt;property name="d2.defaultLoadBalancerStrategyList"&gt; <br class="atl-forced-newline"/>       &lt;list&gt; <br class="atl-forced-newline"/>         &lt;value&gt;degraderV2&lt;/value&gt; <br class="atl-forced-newline"/>         &lt;value&gt;degrader&lt;/value&gt; <br class="atl-forced-newline"/>       &lt;/list&gt; <br class="atl-forced-newline"/> &lt;/property&gt;</p>
      </td>
    </tr>
    <tr>
      <td>
        <p>loadBalancerStrategyProperties</p>
      </td>
      <td>
        <p>Properties of  LoadBalancer. The properties after this item.</p>
      </td>
      <td>
        <p>&lt;entry key="loadBalancerStrategyProperties"&gt; <br class="atl-forced-newline"/>   &lt;map&gt; <br class="atl-forced-newline"/>     &lt;entry key="http.loadBalancer.lowWaterMark" value="5000" /&gt; <br class="atl-forced-newline"/>     &lt;entry key="http.loadBalancer.highWaterMark" value="10000" /&gt;                      <br class="atl-forced-newline"/>    &lt;/map&gt; <br class="atl-forced-newline"/> &lt;/entry&gt;</p>
      </td>
      <td>
        <p>LoadBalancer Properties</p>
      </td>
      <td>
        <p> </p>
      </td>
    </tr>
    <tr>
      <td>
        <p>path</p>
      </td>
      <td>
        <p>Path of your service</p>
      </td>
      <td>
        <p>/savedJobSearch</p>
      </td>
      <td>
        <p>LoadBalancer Properties</p>
      </td>
      <td>
        <p>This determines the URL path for your service</p>
      </td>
    </tr>
    <tr>
      <td>
        <p>clusterName</p>
      </td>
      <td>
        <p>Name of your cluster</p>
      </td>
      <td>
        <p>ProfileCluster</p>
      </td>
      <td>
        <p>LoadBalancer Properties</p>
      </td>
      <td>
        <p> </p>
      </td>
    </tr>
    <tr>
      <td>
        <p>serviceName</p>
      </td>
      <td>
        <p>Name of your service</p>
      </td>
      <td>
        <p>ProfileService</p>
      </td>
      <td>
        <p>LoadBalancer Properties</p>
      </td>
      <td>
        <p> </p>
      </td>
    </tr>
    <tr>
      <td>
        <p>hashMethod</p>
      </td>
      <td>
        <p>What kind of hash method we should use (this is relevant to stickiness)</p>
      </td>
      <td>
        <p>uriRegex</p>
      </td>
      <td>
        <p>LoadBalancer Properties</p>
      </td>
      <td>
        <p>Deprecated use http.loadBalancer.hashMethod</p>
      </td>
    </tr>
    <tr>
      <td>
        <p>hashConfig</p>
      </td>
      <td>
        <p>What's the regex string that we use</p>
      </td>
      <td>
        <p>&lt;entry key="hashConfig"&gt; <br class="atl-forced-newline"/>      &lt;map&gt; <br class="atl-forced-newline"/>          &lt;entry key="regexes"&gt; <br class="atl-forced-newline"/>              &lt;list&gt; <br class="atl-forced-newline"/>                 &lt;value&gt;key=(-?\d+)&lt;/value&gt; <br class="atl-forced-newline"/>              &lt;/list&gt; <br class="atl-forced-newline"/>          &lt;/entry&gt; <br class="atl-forced-newline"/>      &lt;/map&gt; <br class="atl-forced-newline"/>  &lt;/entry&gt;</p>
      </td>
      <td>
        <p>LoadBalancer Properties</p>
      </td>
      <td>
        <p>Deprecated use http.loadBalancer.hashConfig</p>
      </td>
    </tr>
    <tr>
      <td>
        <p>updateIntervalMs</p>
      </td>
      <td>
        <p>Time interval that the load balancer will update the state (meaning should load balancer rebalance the traffic, should it increase the drop rate, etc)</p>
      </td>
      <td>
        <p>5000</p>
      </td>
      <td>
        <p>LoadBalancer Properties</p>
      </td>
      <td>
        <p>Deprecated use http.loadBalancer.updateIntervalMs</p>
      </td>
    </tr>
    <tr>
      <td>
        <p>pointsPerWeight</p>
      </td>
      <td>
        <p>The max number of points a client get in a hashring</p>
      </td>
      <td>
        <p>100</p>
      </td>
      <td>
        <p>LoadBalancer Properties</p>
      </td>
      <td>
        <p>Deprecated use http.loadBalancer.pointsPerWeight</p>
      </td>
    </tr>
    <tr>
      <td>
        <p>lowWaterMark</p>
      </td>
      <td>
        <p>If the cluster average latency is lower than this, we'll reduce the entire cluster drop rate. (This will affect all the clients in the same cluster regardless whether they are healthy or not)</p>
      </td>
      <td>
        <p>500</p>
      </td>
      <td>
        <p>LoadBalancer Properties</p>
      </td>
      <td>
        <p>Deprecated use http.loadBalancer.lowWaterMark</p>
      </td>
    </tr>
    <tr>
      <td>
        <p>highWaterMark</p>
      </td>
      <td>
        <p>If the cluster average latency is higher than this, we'll increase the cluster drop rate.(This will affect all the clients in the same cluster regardless whether they are healthy or not)</p>
      </td>
      <td>
        <p>3000</p>
      </td>
      <td>
        <p>LoadBalancer Properties</p>
      </td>
      <td>
        <p>Deprecated use http.loadBalancer.highWaterMark</p>
      </td>
    </tr>
    <tr>
      <td>
        <p>initialRecoveryLevel</p>
      </td>
      <td>
        <p>Once a cluster gets totally degraded, this is the baseline that the cluster use to start recovering. Let's say a healthy client has 100 points in a hashring. At a complete degraded state, it has 0 point. Let's say the initial recovery level is 0.005, that means the client get 0.5 point not enough to be reintroduced (because a client need at least 1 point)</p>
      </td>
      <td>
        <p>0.01</p>
      </td>
      <td>
        <p>LoadBalancer Properties</p>
      </td>
      <td>
        <p>Deprecated use http.loadBalancer.initialRecoveryLevel</p>
      </td>
    </tr>
    <tr>
      <td>
        <p>ringRampFactor</p>
      </td>
      <td>
        <p>Once a cluster is in the recovery mode, this is the multiplication factor that we use to increase the number of point for a client in the ring. For example: a healthy client has 100 points in a hashring. It's completely degraded now with 0 points. The initialRecoveryLevel is set to 0.005 and ringRampFactor is set to 2. So during the #1 turn of recovery we get 0.5 point. Not enough to be reintroduced into the ring. But at #2 turn, because ringRampFactor is 2, then we get 1 point. Turn #3 we get 2 points, etc.</p>
      </td>
      <td>
        <p>2</p>
      </td>
      <td>
        <p>LoadBalancer Properties</p>
      </td>
      <td>
        <p>Deprecated use http.loadBalancer.ringRampFactor</p>
      </td>
    </tr>
    <tr>
      <td>
        <p>globalStepUp</p>
      </td>
      <td>
        <p>The size of step function when incrementing drop rate in the cluster. Example if globalStepUp = 0.2 <br class="atl-forced-newline"/> drop rate is 0.0 then becomes 0.2 then becomes 0.4 etc as the cluster gets more degraded</p>
      </td>
      <td>
        <p>0.2</p>
      </td>
      <td>
        <p>LoadBalancer Properties</p>
      </td>
      <td>
        <p>Deprecated use http.loadBalancer.globalStepUp</p>
      </td>
    </tr>
    <tr>
      <td>
        <p>globalStepDown</p>
      </td>
      <td>
        <p>Same as globalStepUp except this is for decrementing drop rate</p>
      </td>
      <td>
        <p>0.2</p>
      </td>
      <td>
        <p>LoadBalancer Properties</p>
      </td>
      <td>
        <p>Deprecated use http.loadBalancer.globalStepDown</p>
      </td>
    </tr>
    <tr>
      <td>
        <p>http.loadBalancer.hashMethod</p>
      </td>
      <td>
        <p>What kind of hash method we should use (this is relevant to stickiness)</p>
      </td>
      <td>
        <p>none</p>
      </td>
      <td>
        <p>LoadBalancer Properties</p>
      </td>
      <td>
        <p>Default is none. There are only 2 values permitted here:  none or uriRegex. none means random, uriRegex means use regular expression to hash the request to determine which client we should use.</p>
      </td>
    </tr>
    <tr>
      <td>
        <p>http.loadBalancer.hashConfig</p>
      </td>
      <td>
        <p>What's the regex string that we use</p>
      </td>
      <td>
        <p>&lt;entry key="hashConfig"&gt; <br class="atl-forced-newline"/>      &lt;map&gt; <br class="atl-forced-newline"/>          &lt;entry key="regexes"&gt; <br class="atl-forced-newline"/>              &lt;list&gt; <br class="atl-forced-newline"/>                 &lt;value&gt;key=(-?\d+)&lt;/value&gt; <br class="atl-forced-newline"/>              &lt;/list&gt; <br class="atl-forced-newline"/>          &lt;/entry&gt; <br class="atl-forced-newline"/>      &lt;/map&gt; <br class="atl-forced-newline"/>  &lt;/entry&gt;</p>
      </td>
      <td>
        <p>LoadBalancer Properties</p>
      </td>
      <td>
        <p>If you declare this, you need to define the regexes list that we need to use to parse the URL. In the example on the left, we take the value of some key for example: <a href="http://ela4.blah.com:8302/myService/myPath/key=12321">http://ela4.blah.com:8302/myService/myPath/key=12321</a> then we'll extract 12321 from the URL and use that to create stickiness. </p>
      </td>
    </tr>
    <tr>
      <td>
        <p>http.loadBalancer.updateIntervalMs</p>
      </td>
      <td>
        <p>Time interval that the load balancer will update the state (meaning should load balancer, rebalance the traffic, should it increase the drop rate, etc)</p>
      </td>
      <td>
        <p>5000</p>
      </td>
      <td>
        <p>LoadBalancer Properties</p>
      </td>
      <td>
        <p>set the interval in milliseconds. Default is 5000</p>
      </td>
    </tr>
    <tr>
      <td>
        <p>http.loadBalancer.pointsPerWeight</p>
      </td>
      <td>
        <p>The max number of points a client get in a hashring</p>
      </td>
      <td>
        <p>1000</p>
      </td>
      <td>
        <p>LoadBalancer Properties</p>
      </td>
      <td>
        <p>Default is 100. Increasing this number will increase the computation needed to create a hashring but lead to more even-ness in the hashring.</p>
      </td>
    </tr>
    <tr>
      <td>
        <p>http.loadBalancer.lowWaterMark</p>
      </td>
      <td>
        <p>If the cluster average latency is lower than this, we'll reduce the entire cluster drop rate. (This will affect all the clients in the same cluster regardless whether they are healthy or not)</p>
      </td>
      <td>
        <p>500</p>
      </td>
      <td>
        <p>LoadBalancer Properties</p>
      </td>
      <td>
        <p>Default is 500 milliseconds</p>
      </td>
    </tr>
    <tr>
      <td>
        <p>http.loadBalancer.highWaterMark</p>
      </td>
      <td>
        <p>If the cluster average latency is higher than this, we'll increase the cluster drop rate.(This will affect all the clients in the same cluster regardless whether they are healthy or not)</p>
      </td>
      <td>
        <p>3000</p>
      </td>
      <td>
        <p>LoadBalancer Properties</p>
      </td>
      <td>
        <p>Default is 3000 milliseconds</p>
      </td>
    </tr>
    <tr>
      <td>
        <p>http.loadBalancer.initialRecoveryLevel</p>
      </td>
      <td>
        <p>Once a cluster gets totally degraded, this is the baseline that the cluster use to start recovering. Let's say a healthy client has 100 points in a hashring. At a complete degraded state, it has 0 point. Let's say the initial recovery level is 0.005, that means the client get 0.5 point not enough to be reintroduced (because a client need at least 1 point)</p>
      </td>
      <td>
        <p>0.01</p>
      </td>
      <td>
        <p>LoadBalancer Properties</p>
      </td>
      <td>
        <p>value between 0.0 to 1.0. Default is 0.01</p>
      </td>
    </tr>
    <tr>
      <td>
        <p>http.loadBalancer.ringRampFactor</p>
      </td>
      <td>
        <p>Once a cluster is in the recovery mode, this is the multiplication factor that we use to increase the number of point for a client in the ring. For example: a healthy client has 100 points in a hashring. It's completely degraded now with 0 points. The initialRecoveryLevel is set to 0.005 and ringRampFactor is set to 2. So during the #1 turn of recovery we get 0.5 point. Not enough to be reintroduced into the ring. But at #2 turn, because ringRampFactor is 2, then we get 1 point. Turn #3 we get 2 points, etc.</p>
      </td>
      <td>
        <p>2.0</p>
      </td>
      <td>
        <p>LoadBalancer Properties</p>
      </td>
      <td>
        <p>Default is 1.0</p>
      </td>
    </tr>
    <tr>
      <td>
        <p>http.loadBalancer.globalStepUp</p>
      </td>
      <td>
        <p>The size of step function when incrementing drop rate in the cluster. Example if globalStepUp = 0.2 <br class="atl-forced-newline"/> drop rate is 0.0 then becomes 0.2 then becomes 0.4 etc as the cluster gets more degraded</p>
      </td>
      <td>
        <p>0.2</p>
      </td>
      <td>
        <p>LoadBalancer Properties</p>
      </td>
      <td>
        <p>Default is 0.2</p>
      </td>
    </tr>
    <tr>
      <td>
        <p>http.loadBalancer.globalStepDown</p>
      </td>
      <td>
        <p>Same as http.loadBalancer.globalStepUp except this is for decrementing drop rate</p>
      </td>
      <td>
        <p>0.4</p>
      </td>
      <td>
        <p>LoadBalancer Properties</p>
      </td>
      <td>
        <p>Default is 0.2</p>
      </td>
    </tr>
    <tr>
      <td>
        <p>partitionProperties</p>
      </td>
      <td>
        <p>Properties relevant to partitioning your clusters</p>
      </td>
      <td>
        <p>nothing because this should be used like <br class="atl-forced-newline"/> &lt;property name="partitionProperties"&gt; <br class="atl-forced-newline"/>   &lt;map&gt; <br class="atl-forced-newline"/>    //list your other properties <br class="atl-forced-newline"/>   &lt;/map&gt; <br class="atl-forced-newline"/> &lt;/property&gt;</p>
      </td>
      <td>
        <p>Cluster <br class="atl-forced-newline"/> Properties</p>
      </td>
      <td>
        <p> </p>
      </td>
    </tr>
    <tr>
      <td>
        <p>partitionType</p>
      </td>
      <td>
        <p>The type partitioning your cluster use</p>
      </td>
      <td>
        <p>RANGE</p>
      </td>
      <td>
        <p>Cluster <br class="atl-forced-newline"/> Properties</p>
      </td>
      <td>
        <p>valid values are RANGE, HASH, NONE</p>
      </td>
    </tr>
    <tr>
      <td>
        <p>partitionKeyRegex</p>
      </td>
      <td>
        <p>The regex pattern used to extract key out of URI</p>
      </td>
      <td>
        <p>"(-?\d+)"</p>
      </td>
      <td>
        <p>Cluster <br class="atl-forced-newline"/> Properties</p>
      </td>
      <td>
        <p> </p>
      </td>
    </tr>
    <tr>
      <td>
        <p>partitionSize</p>
      </td>
      <td>
        <p>Only if you choose partitionType RANGE. The size of the partition i.e. what the is the size of the RANGE in one partition</p>
      </td>
      <td>
        <p>100000</p>
      </td>
      <td>
        <p>Cluster <br class="atl-forced-newline"/> Properties</p>
      </td>
      <td>
        <p>if the size is 1000 that means for each partition, we allocate 1000 points. for example if there are 2 partitions: <br class="atl-forced-newline"/> 0-999 belongs to partition A <br class="atl-forced-newline"/> 1000-1999 belongs to partition B <br class="atl-forced-newline"/> 2000 and above will throw an exception</p>
      </td>
    </tr>
    <tr>
      <td>
        <p>partitionCount</p>
      </td>
      <td>
        <p>How many partition in the clusters</p>
      </td>
      <td>
        <p>5</p>
      </td>
      <td>
        <p>Cluster <br class="atl-forced-newline"/> Properties</p>
      </td>
      <td>
        <p>any number</p>
      </td>
    </tr>
    <tr>
      <td>
        <p>keyRangeStart</p>
      </td>
      <td>
        <p>Only if you choose partitionType RANGE.</p>
      </td>
      <td>
        <p>10000</p>
      </td>
      <td>
        <p>Cluster <br class="atl-forced-newline"/> Properties</p>
      </td>
      <td>
        <p>if you have 3 partition with size 100 each and you set the keyRangeStart = 1000. Then if the key is 1200. We'll subtract 1000 out of 1200 and the key becomes 200 and use 200 to find out which partition it goes to. <br class="atl-forced-newline"/> if the key is 900. The key becomes -100 and we'll throw an exception.</p>
      </td>
    </tr>
    <tr>
      <td>
        <p>hashAlgorithm</p>
      </td>
      <td>
        <p>Only if you choose partitionType HASH. You have to give the type of hash</p>
      </td>
      <td>
        <p>MD5</p>
      </td>
      <td>
        <p>Cluster <br class="atl-forced-newline"/> Properties</p>
      </td>
      <td>
        <p>valid values are MODULO and MD5</p>
      </td>
    </tr>
  </tbody>
</table>