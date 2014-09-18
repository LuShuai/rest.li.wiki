<table>
<tbody>
<tr>
    <th>
        <p>Property Name</p>
    </th>
    <th>
        <p>Description</p>
    </th>
</tr>
<tr>
    <td>
        <p>http.queryPostThreshold</p>
    </td>
    <td>
        <p>The max length of a URL before we convert GET into POST because the server buffer header size maybe limited. Default is Integer.MAX_VALUE (a.k.a not enabled).</p>
    </td>
</tr>
<tr>
    <td>
        <p>http.poolSize</p>
    </td>
    <td>
        <p>Maximum size of the underlying HTTP connection pool. Default is 10.</p>
    </td>
</tr>
<tr>
    <td>
        <p>http.requestTimeout</p>
    </td>
    <td>
        <p>Timeout, in ms, to get a connection from the pool or create one, send the request, and receive a response (if applicable). Default is 10000.</p>
    </td>
</tr>
<tr>
    <td>
        <p>http.idleTimeout</p>
    </td>
    <td>
        <p>Interval, in ms, after which idle connections will be automatically closed. Default is 30000.</p>
    </td>
</tr>
<tr>
    <td>
        <p>http.shutdownTimeout</p>
    </td>
    <td>
        <p>Timeout, in ms, the client should wait after shutdown is initiated before terminating outstanding requests. Default is 10000.</p>
    </td>
</tr>
<tr>
    <td>
        <p>http.maxResponseSize</p>
    </td>
    <td>
        <p>Maximum response size, in bytes, that the client can process. Default is 1 MB. </p>
    </td>
</tr>
<tr>
    <td>
        <p>loadBalancerStrategyList</p>
    </td>
    <td>
        <p>List of Strategies that you want to use in your LoadBalancer. Valid values are random, degraderV2, degraderV3. Only degraderV3 support partitioning.</p>
    </td>
</tr>
<tr>
    <td>
        <p>path</p>
    </td>
    <td>
        <p>Context path of your service</p>
    </td>
</tr>
<tr>
    <td>
        <p>clusterName</p>
    </td>
    <td>
        <p>Name of your cluster</p>
    </td>
</tr>
<tr>
    <td>
        <p>serviceName</p>
    </td>
    <td>
        <p>Name of your service</p>
    </td>
</tr>
<tr>
    <td>
        <p>loadBalancerStrategyProperties</p>
    </td>
    <td>
        <p>Properties of LoadBalancer. Basically it's a map of all properties with prefix http.loadBalancer. </p>
    </td>
    <td>
</tr>
<tr>
    <td>
        <p>http.loadBalancer.hashMethod</p>
    </td>
    <td>
        <p>What kind of hash method we should use (this is relevant to stickiness). Valid values are none or uriRegex </p>
    </td>
</tr>
<tr>
    <td>
        <p>http.loadBalancer.hashConfig</p>
    </td>
    <td>
        <p>If you declare this, you need to define the regexes list that we need to use to parse the URL</p>
    </td>
</tr>
<tr>
    <td>
        <p>http.loadBalancer.updateIntervalMs</p>
    </td>
    <td>
        <p>Time interval that the load balancer will update the state (meaning should load balancer, rebalance the traffic, should it increase the drop rate, etc). Default value is 5000.</p>
    </td>
</tr>
<tr>
    <td>
        <p>http.loadBalancer.pointsPerWeight</p>
    </td>
    <td>
        <p>The max number of points a client get in a hashring per 1.0 of weight. Default is 100. Increasing this number will increase the computation needed to create a hashring but lead to more even-ness in the hashring.</p>
    </td>
</tr>
<tr>
    <td>
        <p>http.loadBalancer.lowWaterMark</p>
    </td>
    <td>
        <p>If the cluster average latency, in ms, is lower than this, we'll reduce the entire cluster drop rate. (This will affect all the clients in the same cluster regardless whether they are healthy or not). Default value is 500. </p>
    </td>
</tr>
<tr>
    <td>
        <p>http.loadBalancer.highWaterMark</p>
    </td>
    <td>
        <p>If the cluster average latency is higher than this, in ms, we'll increase the cluster drop rate.(This will affect all the clients in the same cluster regardless whether they are healthy or not). Default value is 3000.</p>
    </td>
</tr>
<tr>
    <td>
        <p>http.loadBalancer.initialRecoveryLevel</p>
    </td>
    <td>
        <p>Once a cluster gets totally degraded, this is the baseline that the cluster use to start recovering. Let's say a healthy client has 100 points in a hashring. At a complete degraded state, it has 0 point. Let's say the initial recovery level is 0.005, that means the client get 0.5 point not enough to be reintroduced (because a client need at least 1 point). Default value is 0.01.</p>
    </td>
</tr>
<tr>
    <td>
        <p>http.loadBalancer.ringRampFactor</p>
    </td>
    <td>
        <p>Once a cluster is in the recovery mode, this is the multiplication factor that we use to increase the number of point for a client in the ring. For example: a healthy client has 100 points in a hashring. It's completely degraded now with 0 points. The initialRecoveryLevel is set to 0.005 and ringRampFactor is set to 2. So during the #1 turn of recovery we get 0.5 point. Not enough to be reintroduced into the ring. But at #2 turn, because ringRampFactor is 2, then we get 1 point. Turn #3 we get 2 points, etc. Default value is 2.</p>
    </td>
</tr>
<tr>
    <td>
        <p>http.loadBalancer.globalStepUp</p>
    </td>
    <td>
        <p>The size of step function when incrementing drop rate in the cluster. Default value is 0.2. Example if globalStepUp = 0.2 <br class="atl-forced-newline"/> drop rate is 0.0 then becomes 0.2 then becomes 0.4 etc as the cluster gets more degraded</p>
    </td>
</tr>
<tr>
    <td>
        <p>http.loadBalancer.globalStepDown</p>
    </td>
    <td>
        <p>Same as http.loadBalancer.globalStepUp except this is for decrementing drop rate</p>
    </td>
</tr>
<tr>
    <td>
        <p>partitionProperties</p>
    </td>
    <td>
        <p>A map containing all the properties relevant to partitioning your clusters.</p>
    </td>
</tr>
<tr>
    <td>
        <p>partitionType</p>
    </td>
    <td>
        <p>The type partitioning your cluster use. Valid values are RANGE, HASH, NONE.</p>
    </td>
</tr>
<tr>
    <td>
        <p>partitionKeyRegex</p>
    </td>
    <td>
        <p>The regex pattern used to extract key out of URI.</p>
    </td>
</tr>
<tr>
    <td>
        <p>partitionSize</p>
    </td>
    <td>
        <p>Only if you choose partitionType RANGE. The size of the partition i.e. what the is the size of the RANGE in one partition</p>
    </td>
</tr>
<tr>
    <td>
        <p>partitionCount</p>
    </td>
    <td>
        <p>How many partition in the clusters</p>
    </td>
</tr>
<tr>
    <td>
        <p>keyRangeStart</p>
    </td>
    <td>
        <p>Only if you choose partitionType RANGE.</p>
    </td>
</tr>
<tr>
    <td>
        <p>hashAlgorithm</p>
    </td>
    <td>
        <p>Only if you choose partitionType HASH. You have to give the type of hash. Valid values are MODULE and MD5.</p>
    </td>
</tr>
</tbody>
</table>
