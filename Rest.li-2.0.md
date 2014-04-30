<h1>Overview</h1>
<p>This is a summary of the wire protocol and developer API changes that the Rest.li team will be introducing in Rest.li 2.0. <strong>This is not an official list of changes!</strong> The purpose of this page is to document the changes we are planning to make for Rest.li 2.0 and is subject to change. When we release Rest.li 2.0 we will update the <a href="https://github.com/linkedin/rest.li/wiki/Rest.li-Protocol">Rest.li protocol documentation</a> to document the new protocol in detail, and we will also release a Rest.li 2.0 CHANGELOG with a list of all our changes.</p>
<p>The "2.0" (short for 2.0.*) is intended as a semantic version number to indicate the version contains backward incompatible changes,  "2.0" is not a rewrite of Rest.li, nor does it indicate a large set of new features for developers.</p>
<p>
  <strong>Deprecation Strategy:</strong>   All code marked deprecated in Rest.li 1.* is slated for removal.  We guarantee developers that if they upgrade to the most recent 1.* version of Rest.li and resolve all deprecated warnings,  that their code will compile against Rest.li 2.0 with they migrate to it.</p>
<h2>What does this mean for the Rest.li project?</h2>
<ul>
  <li>Remove code that has been marked as deprecated for a long time</li>
  <li>We can simplify key sections of the code base, resulting in less code to maintain and fewer touch points when making changes</li>
  <li>A code base that is easier to build additional features and layers on</li>
</ul>
<h2>What does this mean for Rest.li users?</h2>
<ul>
  <li>Significant performance improvements for specific use cases, particularly those that make heavy use of query parameters</li>
  <li>Simpler and more consistent developer API</li>
</ul>
<h1>Summary of changes that will affect Rest.li users</h1>
<ol>
  <li>New URI representations (details below)</li>
  <li>Rename <code>X-LinkedIn</code> headers to <code>X-RestLi</code>. Specifically, <code>X-LinkedIn-Error-Response</code> will be renamed to <code>X-RestLi-Error-Response</code>, and <code>X-LinkedIn-Id</code> to <code>X-RestLi-Id</code>.</li>
  <li>Removing the existing <code>batchGet</code> implementation and making <code>batchGetKV</code> the new implementation of <code>batchGet.</code>
  </li>
  <li>Fix inconsistencies in the Java client builder code for setting parameters for Actions and Finders. If you have a param <code>foo</code> for your Action that generated client builder uses <code>paramFoo</code> to set its value. However, if you have a param <code>foo</code> for your Finder the generated client builder uses <code>fooParam</code> to set its value. We will fix this inconsistency and have both the client builders use <span style="color: rgb(0,0,0);">&lt;param name&gt;Param (e.g. <code>fooParam</code>)</span> to set the values</li>
  <li>Removing inconsistencies between <code>getContext()</code> and injection of params in resource implementations (details below)</li>
  <li>Remove the RPC related methods from our R2 interfaces</li>
</ol>
<p>
  <em>Note: If you are using the generated Java client builders and Java clients, you will not be affected by changes (1) and (2) above as our code internally handles differences between the 1.0 and 2.0 protocols. These changes only come into play if you are not using Java client builders and are handcrafting request URIs and manually parsing responses.</em>
</p>
<h1>New URI Representations</h1>
<h2>Why are we making these changes?</h2>
<p>URIs in Rest.li 1.0 are currently quite complex and hard to read. There are also several inconsistencies in our URI format. We believe that Rest.li 2.0 would be a good time to reduce this complexity, fix our inconsistencies, and improve our URI format.</p>
<h2>How the URIs will change</h2>
<p>
  <em>(spaces added artificially to improve readability. Actual wire protocol will not use spaces)</em>
</p>
<table>
  <tbody>
    <tr>
      <th>Request Details</th>
      <th>Rest.li 1.0 URI</th>
      <th>Rest.li 2.0 URI</th>
    </tr>
    <tr>
      <td>GET on a resource with primitive-type keys</td>
      <td>/resource/1</td>
      <td>/resource/1</td>
    </tr>
    <tr>
      <td>BATCH GET on a resource with primitive-type keys</td>
      <td>
        <p>
          <span>/resource?ids=1&amp;ids=2&amp;ids=3&amp;ids=4</span>
        </p>
      </td>
      <td>
        <p>
          <span>/resource?ids=List(1,2,3,4)</span>
        </p>
      </td>
    </tr>
    <tr>
      <td>GET on a resource with complex keys</td>
      <td>
        <span>/resource/$params.a=value&amp;$params.b=value&amp;keyPart1=value1&amp;keyPart2=value2</span>
      </td>
      <td>
        <p>
          <span>/resource/($params:(a:value,b:value),</span>
          <span>
            <span>keyPart1:value1,keyPart2:value2</span>
          </span>
          <span>)</span>
        </p>
      </td>
    </tr>
    <tr>
      <td colspan="1">BATCH GET on a resource with complex keys</td>
      <td colspan="1">
        <p>
          <span>/resource?</span>
          <span>ids[0].$params.a=value&amp;ids[0].$params.b=value&amp;ids[0].keyPart1=value1&amp;ids[0].keyPart2=value2&amp; </span>
          <span>ids[1].$params.a=anotherValue&amp;ids[1]$params.b=anotherValue&amp;</span>
          <span>ids[1].keyPart1=value21&amp;ids[1].keyPart2=value22</span>
        </p>
      </td>
      <td colspan="1">
        <p>
          <span>/resource?ids=List(($params:(a:value,b:value),keyPart1:value1,keyPart2=value2</span>
          <span>),($params:(a:anotherValue, b:yetAnotherValue),keyPart1:value21,keypart2:value22))</span>
        </p>
      </td>
    </tr>
    <tr>
      <td colspan="1">GET on an association resource (compound key)</td>
      <td colspan="1">/resource/stringKey=string&amp;longKey=5</td>
      <td colspan="1">/resource/(stringKey:string,longKey:5)</td>
    </tr>
    <tr>
      <td colspan="1">BATCH GET on an association resource (compound key)</td>
      <td colspan="1">/resource?ids=stringKey%3Done%26longKey%3D1&amp;ids=stringKey%3Dtwo%26longKey%3D2</td>
      <td colspan="1">/resource?ids=List((stringKey:one,longKey:1),(stringKey:two,longKey:2))</td>
    </tr>
    <tr>
      <td colspan="1">FINDER with a complex query parameter</td>
      <td colspan="1">
        <p>/resource?<span>q=myFinder&amp;param.aList[0]=foo&amp;param.aList[1]=bar&amp;param.aList[2]=baz&amp; </span>
          <span>param.anObject.aField=1&amp;param.anObject.anotherField=value</span>
        </p>
      </td>
      <td colspan="1">/resource?q=myFinder&amp;param=(aList:List(foo,bar,baz), anObject:(aField:1,anotherField:value))</td>
    </tr>
  </tbody>
</table>
<p>Unlike Rest.li 1.0 URIs, Rest.li 2.0 URIs can also send empty maps/objects and empty list information in the URI.  If you attempted to send this sort of information previously, it would become lost, and treated as if it was a null/uninitialized field. Users had to work around this bug as fixing it would be a backwards incompatible change that we did not want to introduce in our 1.x releases. However, since 2.x will be backwards incompatible with 1.x we are free to make the following changes:</p>
<table>
  <tbody>
    <tr>
      <th>Request Details</th>
      <th>Rest.li 1.0 URI</th>
      <th>Rest.li 2.0 URI</th>
    </tr>
    <tr>
      <td>FINDER with list param; client attempts to send empty list</td>
      <td>
        <p>/resource?q=finderWithList</p>
        <p>(note the lack of myListParam at all)</p>
      </td>
      <td>/resource?q=finderWithList&amp;myListParam=List()</td>
    </tr>
    <tr>
      <td>FINDER with map param; one of the param's map values is an empty object</td>
      <td>
        <p>/resource?q=finderWithMap&amp;myMapParam.key1.a=1&amp;myMapParam.key1.b=2</p>
        <p>(note the complete lack of key2 in the URI at all)</p>
      </td>
      <td>/resource?q=finderWithObject&amp;myMapParam=(key1:(a:1,b:2),key2:())</td>
    </tr>
  </tbody>
</table>
<p>Empty strings are now a special case. They must be represented with two single quotes. Previously all empty Strings would simply appear as nothing. Here is what the empty string looks like in a URI:</p>
<table>
  <tbody>
    <tr>
      <th>Request Details</th>
      <th>Rest.li 1.0</th>
      <th>Rest.li 2.0</th>
    </tr>
    <tr>
      <td>FINDER with string param; client attempts to send empty string</td>
      <td>/resource?q=finderWithString&amp;myStringParam=</td>
      <td>/resource?q=finderWithString&amp;myStringParam=''</td>
    </tr>
    <tr>
      <td colspan="1">FINDER with list param; client attempts to send list containing a single empty string</td>
      <td colspan="1">/resource?q=finderWithList&amp;myListParam[0]=</td>
      <td colspan="1">/resource?q=finderWithList&amp;myListParam=List('')</td>
    </tr>
  </tbody>
</table>
<p>In general the above changes are changes to the way keys are encoded.  Since keys show up in other places the impact of this change is not constrainted to URIs.  In particular, response bodies that contain keys (like a response from a <code>batchGetKV</code> request, or a <code>batchUpdate</code>, etc.) will have the new encoding format.  Here are some examples of how keys will look in request or response bodies:</p>
<table>
  <tbody>
    <tr>
      <th>Key Type</th>
      <th>Rest.li 1.0</th>
      <th>Rest.li 2.0</th>
    </tr>
    <tr>
      <td>primitive key, long</td>
      <td>3</td>
      <td>3</td>
    </tr>
    <tr>
      <td>primitive key, string</td>
      <td>someKey</td>
      <td>someKey</td>
    </tr>
    <tr>
      <td colspan="1">Compound Key, like those from an Association</td>
      <td colspan="1">
        <span>stringKey=string&amp;longKey=5</span>
      </td>
      <td colspan="1">(stringKey:string,longKey:5)</td>
    </tr>
    <tr>
      <td colspan="1">Complex Key*</td>
      <td colspan="1">$complex.a=value&amp;$complex.b=value&amp;keyPart1=value1&amp;keyPart2=value2</td>
      <td colspan="1">
        <span>($complex:(a:value,b:value),keyPart1:value1,keyPart2=value2</span>
        <span>)</span>
      </td>
    </tr>
  </tbody>
</table>
<p>
  <em>*note that Complex Keys in response bodies do not contain their params, and in Rest.li 1.0, they are URI encoded.</em>
</p>
<h1>Removing inconsistencies between getContext() and injection of params in resource implementations</h1>
<p>If you want to access a query parameter in a method in your resource implementation you use the <code>@QueryParam</code> annotation. However, if you want to access a header value you have to do <code>getContext().getRequestHeaders(...)</code>. If you are using a free form resource (i.e. one that implements the <code>KeyValueResource</code> interface) there is no way to access the context.</p>
<p>In order to remove the above inconsistencies we will use injection for query params as well as headers. The following table describes the changes:</p>
<table>
  <tbody>
    <tr>
      <th>
        <div class="tablesorter-header-inner">Rest.li 1.0</div>
      </th>
      <th>
        <div class="tablesorter-header-inner">Rest.li 2.0</div>
      </th>
      <th colspan="1">
        <div class="tablesorter-header-inner">Notes</div>
      </th>
    </tr>
    <tr>
      <td>
        <code>getContext()</code>
      </td>
      <td>
        <code>@Context (on param)</code>
      </td>
      <td colspan="1">
        <p>To access <code>ResourceContext</code>, replace <code>getContext()</code> with a <code>@Context</code> injector.  E.g.</p>
        <pre>public Greeting get(Key key, @Context context) { ... }</pre>
      </td>
    </tr>
    <tr>
      <td colspan="1">
        <code>@QueryParam</code>
      </td>
      <td colspan="1">
        <code>@QueryParam</code>
      </td>
      <td colspan="1"> </td>
    </tr>
    <tr>
      <td colspan="1">
        <code>@Projection</code>
      </td>
      <td colspan="1">
        <code>@ProjectionParam</code>
      </td>
      <td colspan="1">Uniformly use the "param" suffix.</td>
    </tr>
    <tr>
      <td>
        <code>@ParSeqContext</code>
      </td>
      <td>
        <code>@ParSeqContext</code>
      </td>
      <td colspan="1"> </td>
    </tr>
    <tr>
      <td colspan="1">
        <code>@Keys</code>
      </td>
      <td colspan="1">
        <code>@KeysParam</code>
      </td>
      <td colspan="1">Uniformly use the "param" suffix.</td>
    </tr>
    <tr>
      <td>
        <code>@Context</code>
      </td>
      <td>
        <code>@PagingParam</code>
      </td>
      <td colspan="1">
        <p>Rename the pre-existing <code>@Context</code> to <code>@PagingParam</code>
        </p>
      </td>
    </tr>
    <tr>
      <td colspan="1">
        <code>@CallbackParam</code>
      </td>
      <td colspan="1">
        <code>@CallbackParam</code>
      </td>
      <td colspan="1"> </td>
    </tr>
    <tr>
      <td colspan="1">
        <code>@ActionParam</code>
      </td>
      <td colspan="1">
        <code>@ActionParam</code>
      </td>
      <td colspan="1"> </td>
    </tr>
    <tr>
      <td colspan="1"> </td>
      <td colspan="1">
        <code>@HeaderParam</code>
      </td>
      <td colspan="1">
        <p>Add <code>@HeaderParam("&lt;header-name&gt;")</code> to read a particular request header.</p>
      </td>
    </tr>
  </tbody>
</table>
<p>
  <em>
    <br/>
  </em>
</p>
