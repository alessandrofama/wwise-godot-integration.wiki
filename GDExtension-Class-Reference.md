

<h3>Navigation</h3>
<ul>
<li class="toctree-l1"><a class="reference internal" href="#document-class_waapi">Waapi</a></li>
<li class="toctree-l1"><a class="reference internal" href="#document-class_wwise">Wwise</a></li>
<li class="toctree-l1"><a class="reference internal" href="#document-class_wwisebank">WwiseBank</a></li>
<li class="toctree-l1"><a class="reference internal" href="#document-class_wwiseevent">WwiseEvent</a></li>
<li class="toctree-l1"><a class="reference internal" href="#document-class_wwisertpc">WwiseRTPC</a></li>
<li class="toctree-l1"><a class="reference internal" href="#document-class_wwisestate">WwiseState</a></li>
<li class="toctree-l1"><a class="reference internal" href="#document-class_wwiseswitch">WwiseSwitch</a></li>
<li class="toctree-l1"><a class="reference internal" href="#document-class_wwisetrigger">WwiseTrigger</a></li>
</ul>
            
  <section id="all-classes">
<span id="doc-class-reference"></span><h1>All classes<a class="headerlink" href="#all-classes" title="Link to this heading">¶</a></h1>
</section>
<section id="variant-types">
<h1>Variant types<a class="headerlink" href="#variant-types" title="Link to this heading">¶</a></h1>
<div class="toctree-wrapper compound" id="toc-class-ref-variants">
<span id="document-class_waapi"></span><section id="waapi">
<span id="class-waapi"></span><h2>Waapi<a class="headerlink" href="#waapi" title="Link to this heading">¶</a></h2>
<p><strong>Inherits:</strong></p>
<div class="contribute docutils container">
<p>There is currently no description for this class. Please help us by <span class="xref std std-ref">contributing one</span>!</p>
</div>
<section class="classref-reftable-group" id="methods">
<h3>Methods<a class="headerlink" href="#methods" title="Link to this heading">¶</a></h3>
<table class="docutils align-default">
<tbody>
<tr class="row-odd"><td><p><code class="docutils literal notranslate"><span class="pre">Dictionary</span></code></p></td>
<td><p><a class="reference internal" href="#class-waapi-method-client-call"><span class="std std-ref">client_call</span></a>(uri: <code class="docutils literal notranslate"><span class="pre">String</span></code>, args: <code class="docutils literal notranslate"><span class="pre">String</span></code>, options: <code class="docutils literal notranslate"><span class="pre">String</span></code>)</p></td>
</tr>
<tr class="row-even"><td><p><code class="docutils literal notranslate"><span class="pre">Dictionary</span></code></p></td>
<td><p><a class="reference internal" href="#class-waapi-method-client-call-with-timeout"><span class="std std-ref">client_call_with_timeout</span></a>(uri: <code class="docutils literal notranslate"><span class="pre">String</span></code>, args: <code class="docutils literal notranslate"><span class="pre">String</span></code>, options: <code class="docutils literal notranslate"><span class="pre">String</span></code>, timeout_ms: <code class="docutils literal notranslate"><span class="pre">int</span></code>)</p></td>
</tr>
<tr class="row-odd"><td><p><code class="docutils literal notranslate"><span class="pre">bool</span></code></p></td>
<td><p><a class="reference internal" href="#class-waapi-method-connect-client"><span class="std std-ref">connect_client</span></a>(uri: <code class="docutils literal notranslate"><span class="pre">String</span></code>, port: <code class="docutils literal notranslate"><span class="pre">int</span></code>)</p></td>
</tr>
<tr class="row-even"><td><p><abbr title="No return value.">void</abbr></p></td>
<td><p><a class="reference internal" href="#class-waapi-method-disconnect-client"><span class="std std-ref">disconnect_client</span></a>()</p></td>
</tr>
<tr class="row-odd"><td><p><code class="docutils literal notranslate"><span class="pre">String</span></code></p></td>
<td><p><a class="reference internal" href="#class-waapi-method-get-last-string"><span class="std std-ref">get_last_string</span></a>()</p></td>
</tr>
<tr class="row-even"><td><p><code class="docutils literal notranslate"><span class="pre">bool</span></code></p></td>
<td><p><a class="reference internal" href="#class-waapi-method-is-client-connected"><span class="std std-ref">is_client_connected</span></a>()</p></td>
</tr>
<tr class="row-odd"><td><p><abbr title="No return value.">void</abbr></p></td>
<td><p><a class="reference internal" href="#class-waapi-method-process-callbacks"><span class="std std-ref">process_callbacks</span></a>()</p></td>
</tr>
<tr class="row-even"><td><p><code class="docutils literal notranslate"><span class="pre">Dictionary</span></code></p></td>
<td><p><a class="reference internal" href="#class-waapi-method-subscribe"><span class="std std-ref">subscribe</span></a>(uri: <code class="docutils literal notranslate"><span class="pre">String</span></code>, options: <code class="docutils literal notranslate"><span class="pre">String</span></code>)</p></td>
</tr>
<tr class="row-odd"><td><p><code class="docutils literal notranslate"><span class="pre">Dictionary</span></code></p></td>
<td><p><a class="reference internal" href="#class-waapi-method-subscribe-with-timeout"><span class="std std-ref">subscribe_with_timeout</span></a>(uri: <code class="docutils literal notranslate"><span class="pre">String</span></code>, options: <code class="docutils literal notranslate"><span class="pre">String</span></code>, timeout_ms: <code class="docutils literal notranslate"><span class="pre">int</span></code>)</p></td>
</tr>
<tr class="row-even"><td><p><code class="docutils literal notranslate"><span class="pre">Dictionary</span></code></p></td>
<td><p><a class="reference internal" href="#class-waapi-method-unsubscribe"><span class="std std-ref">unsubscribe</span></a>(subscription_id: <code class="docutils literal notranslate"><span class="pre">int</span></code>)</p></td>
</tr>
<tr class="row-odd"><td><p><code class="docutils literal notranslate"><span class="pre">Dictionary</span></code></p></td>
<td><p><a class="reference internal" href="#class-waapi-method-unsubscribe-with-timeout"><span class="std std-ref">unsubscribe_with_timeout</span></a>(subscription_id: <code class="docutils literal notranslate"><span class="pre">int</span></code>, timeout_ms: <code class="docutils literal notranslate"><span class="pre">int</span></code>)</p></td>
</tr>
</tbody>
</table>
</section>
<hr class="classref-section-separator docutils" />
<section class="classref-descriptions-group" id="signals">
<h3>Signals<a class="headerlink" href="#signals" title="Link to this heading">¶</a></h3>
<p class="classref-signal" id="class-waapi-signal-wamp-event"><strong>wamp_event</strong>(data: <code class="docutils literal notranslate"><span class="pre">Dictionary</span></code>) <a class="reference internal" href="#class-waapi-signal-wamp-event"><span class="std std-ref">🔗</span></a></p>
<div class="contribute docutils container">
<p>There is currently no description for this signal. Please help us by <span class="xref std std-ref">contributing one</span>!</p>
</div>
</section>
<hr class="classref-section-separator docutils" />
<section class="classref-descriptions-group" id="method-descriptions">
<h3>Method Descriptions<a class="headerlink" href="#method-descriptions" title="Link to this heading">¶</a></h3>
<p class="classref-method" id="class-waapi-method-client-call"><code class="docutils literal notranslate"><span class="pre">Dictionary</span></code> <strong>client_call</strong>(uri: <code class="docutils literal notranslate"><span class="pre">String</span></code>, args: <code class="docutils literal notranslate"><span class="pre">String</span></code>, options: <code class="docutils literal notranslate"><span class="pre">String</span></code>) <a class="reference internal" href="#class-waapi-method-client-call"><span class="std std-ref">🔗</span></a></p>
<p>Calls the Waapi client with a given <code class="docutils literal notranslate"><span class="pre">uri</span></code>, <code class="docutils literal notranslate"><span class="pre">arguments</span></code> and <code class="docutils literal notranslate"><span class="pre">options</span></code>.</p>
<p>Example of usage:</p>
<div class="highlight-default notranslate"><div class="highlight"><pre><span></span><span class="n">var</span> <span class="n">json</span><span class="p">:</span> <span class="n">JSON</span> <span class="o">=</span> <span class="n">JSON</span><span class="o">.</span><span class="n">new</span><span class="p">()</span>
<span class="n">var</span> <span class="n">connectResult</span> <span class="o">=</span> <span class="n">Waapi</span><span class="o">.</span><span class="n">connect_client</span><span class="p">(</span><span class="s2">&quot;127.0.0.1&quot;</span><span class="p">,</span> <span class="mi">8080</span><span class="p">)</span>
<span class="k">if</span> <span class="n">connectResult</span><span class="p">:</span>
    <span class="n">var</span> <span class="n">args</span> <span class="o">=</span> <span class="p">{</span><span class="s2">&quot;from&quot;</span><span class="p">:</span> <span class="p">{</span><span class="s2">&quot;ofType&quot;</span><span class="p">:</span> <span class="p">[</span><span class="s2">&quot;Project&quot;</span><span class="p">,</span> <span class="s2">&quot;Bus&quot;</span><span class="p">,</span> <span class="s2">&quot;Switch&quot;</span><span class="p">,</span> <span class="s2">&quot;State&quot;</span><span class="p">,</span> <span class="s2">&quot;Event&quot;</span><span class="p">,</span> <span class="s2">&quot;SoundBank&quot;</span><span class="p">]}}</span>
    <span class="n">var</span> <span class="n">options</span> <span class="o">=</span> <span class="p">{</span><span class="s2">&quot;return&quot;</span><span class="p">:</span> <span class="p">[</span><span class="s2">&quot;name&quot;</span><span class="p">,</span> <span class="s2">&quot;type&quot;</span><span class="p">,</span> <span class="s2">&quot;workunit&quot;</span><span class="p">,</span> <span class="s2">&quot;path&quot;</span><span class="p">,</span> <span class="s2">&quot;shortId&quot;</span><span class="p">]}</span>
    <span class="n">var</span> <span class="nb">dict</span> <span class="o">=</span> <span class="n">Waapi</span><span class="o">.</span><span class="n">client_call</span><span class="p">(</span><span class="s2">&quot;ak.wwise.core.object.get&quot;</span><span class="p">,</span> <span class="n">JSON</span><span class="o">.</span><span class="n">stringify</span><span class="p">(</span><span class="n">args</span><span class="p">),</span> <span class="n">JSON</span><span class="o">.</span><span class="n">stringify</span><span class="p">(</span><span class="n">options</span><span class="p">))</span>
    <span class="n">var</span> <span class="n">json_document</span> <span class="o">=</span> <span class="n">json</span><span class="o">.</span><span class="n">parse</span><span class="p">(</span><span class="nb">dict</span><span class="p">[</span><span class="s2">&quot;result_string&quot;</span><span class="p">])</span>
    <span class="k">if</span> <span class="n">json_document</span> <span class="o">==</span> <span class="n">OK</span><span class="p">:</span>
        <span class="k">if</span> <span class="n">json</span><span class="o">.</span><span class="n">data</span><span class="o">.</span><span class="n">has</span><span class="p">(</span><span class="s2">&quot;return&quot;</span><span class="p">):</span>
            <span class="nb">print</span><span class="p">(</span><span class="n">json</span><span class="o">.</span><span class="n">data</span><span class="p">[</span><span class="s2">&quot;return&quot;</span><span class="p">])</span>
        <span class="k">if</span> <span class="n">Waapi</span><span class="o">.</span><span class="n">is_client_connected</span><span class="p">():</span>
            <span class="n">Waapi</span><span class="o">.</span><span class="n">disconnect_client</span><span class="p">()</span>
</pre></div>
</div>
<p>Returns a Dictionary with keys <code class="docutils literal notranslate"><span class="pre">call_result</span></code>, <code class="docutils literal notranslate"><span class="pre">result_string</span></code>.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-waapi-method-client-call-with-timeout"><code class="docutils literal notranslate"><span class="pre">Dictionary</span></code> <strong>client_call_with_timeout</strong>(uri: <code class="docutils literal notranslate"><span class="pre">String</span></code>, args: <code class="docutils literal notranslate"><span class="pre">String</span></code>, options: <code class="docutils literal notranslate"><span class="pre">String</span></code>, timeout_ms: <code class="docutils literal notranslate"><span class="pre">int</span></code>) <a class="reference internal" href="#class-waapi-method-client-call-with-timeout"><span class="std std-ref">🔗</span></a></p>
<p>Calls the Waapi client with a given <code class="docutils literal notranslate"><span class="pre">uri</span></code>, <code class="docutils literal notranslate"><span class="pre">args</span></code> and <code class="docutils literal notranslate"><span class="pre">options</span></code>, specifying a timeout in milliseconds.</p>
<p>Returns a Dictionary with keys <code class="docutils literal notranslate"><span class="pre">call_result</span></code>, <code class="docutils literal notranslate"><span class="pre">result_string</span></code>.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-waapi-method-connect-client"><code class="docutils literal notranslate"><span class="pre">bool</span></code> <strong>connect_client</strong>(uri: <code class="docutils literal notranslate"><span class="pre">String</span></code>, port: <code class="docutils literal notranslate"><span class="pre">int</span></code>) <a class="reference internal" href="#class-waapi-method-connect-client"><span class="std std-ref">🔗</span></a></p>
<p>Connects the Waapi client at the given <code class="docutils literal notranslate"><span class="pre">uri</span></code> and <code class="docutils literal notranslate"><span class="pre">port</span></code>.</p>
<p>The Wwise authoring application should be open and available at the given location and port in order for this call to succeed.</p>
<p>Example:</p>
<div class="highlight-default notranslate"><div class="highlight"><pre><span></span><span class="n">var</span> <span class="n">connect_result</span> <span class="o">=</span> <span class="n">Waapi</span><span class="o">.</span><span class="n">connect_client</span><span class="p">(</span><span class="s2">&quot;127.0.0.1&quot;</span><span class="p">,</span> <span class="mi">8080</span><span class="p">)</span>
<span class="k">if</span> <span class="n">connect_result</span><span class="p">:</span>
    <span class="k">pass</span> <span class="c1"># Do something...</span>
</pre></div>
</div>
<p>Returns <code class="docutils literal notranslate"><span class="pre">true</span></code> if the connection succeeded.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-waapi-method-disconnect-client"><abbr title="No return value.">void</abbr> <strong>disconnect_client</strong>() <a class="reference internal" href="#class-waapi-method-disconnect-client"><span class="std std-ref">🔗</span></a></p>
<p>Disconnects the client.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-waapi-method-get-last-string"><code class="docutils literal notranslate"><span class="pre">String</span></code> <strong>get_last_string</strong>() <a class="reference internal" href="#class-waapi-method-get-last-string"><span class="std std-ref">🔗</span></a></p>
<p>Gets the last string result from <a class="reference internal" href="#class-waapi-method-subscribe"><span class="std std-ref">subscribe</span></a>, <a class="reference internal" href="#class-waapi-method-unsubscribe"><span class="std std-ref">unsubscribe</span></a> or <a class="reference internal" href="#class-waapi-method-client-call"><span class="std std-ref">client_call</span></a>.</p>
<p>Useful for debugging.</p>
<p>Returns a <code class="docutils literal notranslate"><span class="pre">result</span></code> string.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-waapi-method-is-client-connected"><code class="docutils literal notranslate"><span class="pre">bool</span></code> <strong>is_client_connected</strong>() <a class="reference internal" href="#class-waapi-method-is-client-connected"><span class="std std-ref">🔗</span></a></p>
<p>Checks the connection status of the Waapi client.</p>
<p>Returns <code class="docutils literal notranslate"><span class="pre">true</span></code> if the client is connected, <code class="docutils literal notranslate"><span class="pre">false</span></code> otherwise.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-waapi-method-process-callbacks"><abbr title="No return value.">void</abbr> <strong>process_callbacks</strong>() <a class="reference internal" href="#class-waapi-method-process-callbacks"><span class="std std-ref">🔗</span></a></p>
<div class="contribute docutils container">
<p>There is currently no description for this method. Please help us by <span class="xref std std-ref">contributing one</span>!</p>
</div>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-waapi-method-subscribe"><code class="docutils literal notranslate"><span class="pre">Dictionary</span></code> <strong>subscribe</strong>(uri: <code class="docutils literal notranslate"><span class="pre">String</span></code>, options: <code class="docutils literal notranslate"><span class="pre">String</span></code>) <a class="reference internal" href="#class-waapi-method-subscribe"><span class="std std-ref">🔗</span></a></p>
<p>Subscribes the Waapi client to changes to the Wwise project in the authoring app, in order to get the data dictionary with keys <code class="docutils literal notranslate"><span class="pre">subscription_id</span></code>, <code class="docutils literal notranslate"><span class="pre">subscribe_result</span></code> and <code class="docutils literal notranslate"><span class="pre">result_string</span></code>.</p>
<p>The signal <code class="docutils literal notranslate"><span class="pre">wamp_event</span></code> should be connected in GDScript, e.g.</p>
<div class="highlight-default notranslate"><div class="highlight"><pre><span></span><span class="n">func</span> <span class="n">_ready</span><span class="p">()</span> <span class="o">-&gt;</span> <span class="n">void</span><span class="p">:</span>
    <span class="n">Waapi</span><span class="o">.</span><span class="n">connect</span><span class="p">(</span><span class="s2">&quot;wamp_event&quot;</span><span class="p">,</span> <span class="n">_on_wamp_event</span><span class="p">)</span>

<span class="n">func</span> <span class="n">_on_wamp_event</span><span class="p">(</span><span class="n">data</span><span class="p">:</span> <span class="n">Dictionary</span><span class="p">)</span> <span class="o">-&gt;</span> <span class="n">void</span><span class="p">:</span>
    <span class="nb">print</span><span class="p">(</span><span class="n">data</span><span class="p">)</span>
</pre></div>
</div>
<p>Returns a dictionary with keys <code class="docutils literal notranslate"><span class="pre">subscription_id</span></code>, <code class="docutils literal notranslate"><span class="pre">subscribe_result</span></code> and <code class="docutils literal notranslate"><span class="pre">result_string</span></code>.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-waapi-method-subscribe-with-timeout"><code class="docutils literal notranslate"><span class="pre">Dictionary</span></code> <strong>subscribe_with_timeout</strong>(uri: <code class="docutils literal notranslate"><span class="pre">String</span></code>, options: <code class="docutils literal notranslate"><span class="pre">String</span></code>, timeout_ms: <code class="docutils literal notranslate"><span class="pre">int</span></code>) <a class="reference internal" href="#class-waapi-method-subscribe-with-timeout"><span class="std std-ref">🔗</span></a></p>
<p>Subscribes the Waapi client to changes to the Wwise project in the authoring app and returns after some timeout in milliseconds has passed.</p>
<p>Works similarly to <a class="reference internal" href="#class-waapi-method-subscribe"><span class="std std-ref">subscribe</span></a> but with a timeout.</p>
<p>Return a dictionary with keys <code class="docutils literal notranslate"><span class="pre">subscription_id</span></code>, <code class="docutils literal notranslate"><span class="pre">subscribe_result</span></code> and <code class="docutils literal notranslate"><span class="pre">result_string.</span></code></p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-waapi-method-unsubscribe"><code class="docutils literal notranslate"><span class="pre">Dictionary</span></code> <strong>unsubscribe</strong>(subscription_id: <code class="docutils literal notranslate"><span class="pre">int</span></code>) <a class="reference internal" href="#class-waapi-method-unsubscribe"><span class="std std-ref">🔗</span></a></p>
<p>Unsubscribes the Waapi client to changes to the Wwise project in the authoring app, given a subscription ID.</p>
<p>Returns a Dictionary with keys <code class="docutils literal notranslate"><span class="pre">unsubscribe_result</span></code>, <code class="docutils literal notranslate"><span class="pre">result_string</span></code>.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-waapi-method-unsubscribe-with-timeout"><code class="docutils literal notranslate"><span class="pre">Dictionary</span></code> <strong>unsubscribe_with_timeout</strong>(subscription_id: <code class="docutils literal notranslate"><span class="pre">int</span></code>, timeout_ms: <code class="docutils literal notranslate"><span class="pre">int</span></code>) <a class="reference internal" href="#class-waapi-method-unsubscribe-with-timeout"><span class="std std-ref">🔗</span></a></p>
<p>Unsubscribes the Waapi client to changes to the Wwise project in the authoring app with a timeout in milliseconds.</p>
<p>Works similarly to <a class="reference internal" href="#class-waapi-method-unsubscribe"><span class="std std-ref">unsubscribe</span></a> but with a timeout.</p>
<p>Returns a Dictionary with keys <code class="docutils literal notranslate"><span class="pre">unsubscribe_result</span></code>, <code class="docutils literal notranslate"><span class="pre">result_string</span></code>.</p>
</section>
</section>
<span id="document-class_wwise"></span><section id="wwise">
<span id="class-wwise"></span><h2>Wwise<a class="headerlink" href="#wwise" title="Link to this heading">¶</a></h2>
<p><strong>Inherits:</strong></p>
<p>Wwise Singleton</p>
<section class="classref-introduction-group" id="tutorials">
<h3>Tutorials<a class="headerlink" href="#tutorials" title="Link to this heading">¶</a></h3>
<ul class="simple">
<li><p><a class="reference external" href="https://github.com/alessandrofama/wwise-godot-integration/wiki">Wwise Integration for Godot Wiki</a></p></li>
</ul>
</section>
<section class="classref-reftable-group" id="methods">
<h3>Methods<a class="headerlink" href="#methods" title="Link to this heading">¶</a></h3>
<table class="docutils align-default">
<tbody>
<tr class="row-odd"><td><p><code class="docutils literal notranslate"><span class="pre">bool</span></code></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-add-output"><span class="std std-ref">add_output</span></a>(share_set: <code class="docutils literal notranslate"><span class="pre">String</span></code>, output_id: <code class="docutils literal notranslate"><span class="pre">int</span></code>)</p></td>
</tr>
<tr class="row-even"><td><p><code class="docutils literal notranslate"><span class="pre">bool</span></code></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-execute-action-on-event-id"><span class="std std-ref">execute_action_on_event_id</span></a>(event_id: <code class="docutils literal notranslate"><span class="pre">int</span></code>, action_type: AkUtils.AkActionOnEventType, game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, transition_duration: <code class="docutils literal notranslate"><span class="pre">int</span></code> = 0, fade_curve: AkUtils.AkCurveInterpolation = 4, playing_id: <code class="docutils literal notranslate"><span class="pre">int</span></code> = 0)</p></td>
</tr>
<tr class="row-odd"><td><p><code class="docutils literal notranslate"><span class="pre">Dictionary</span></code></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-get-playing-segment-info"><span class="std std-ref">get_playing_segment_info</span></a>(playing_id: <code class="docutils literal notranslate"><span class="pre">int</span></code>, extrapolate: <code class="docutils literal notranslate"><span class="pre">bool</span></code>)</p></td>
</tr>
<tr class="row-even"><td><p><code class="docutils literal notranslate"><span class="pre">float</span></code></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-get-rtpc-value"><span class="std std-ref">get_rtpc_value</span></a>(name: <code class="docutils literal notranslate"><span class="pre">String</span></code>, game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>)</p></td>
</tr>
<tr class="row-odd"><td><p><code class="docutils literal notranslate"><span class="pre">float</span></code></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-get-rtpc-value-id"><span class="std std-ref">get_rtpc_value_id</span></a>(id: <code class="docutils literal notranslate"><span class="pre">int</span></code>, game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>)</p></td>
</tr>
<tr class="row-even"><td><p><code class="docutils literal notranslate"><span class="pre">int</span></code></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-get-sample-tick"><span class="std std-ref">get_sample_tick</span></a>()</p></td>
</tr>
<tr class="row-odd"><td><p><code class="docutils literal notranslate"><span class="pre">int</span></code></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-get-source-play-position"><span class="std std-ref">get_source_play_position</span></a>(playing_id: <code class="docutils literal notranslate"><span class="pre">int</span></code>, extrapolate: <code class="docutils literal notranslate"><span class="pre">bool</span></code>)</p></td>
</tr>
<tr class="row-even"><td><p><abbr title="No return value.">void</abbr></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-init"><span class="std std-ref">init</span></a>()</p></td>
</tr>
<tr class="row-odd"><td><p><code class="docutils literal notranslate"><span class="pre">bool</span></code></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-is-initialized"><span class="std std-ref">is_initialized</span></a>()</p></td>
</tr>
<tr class="row-even"><td><p><code class="docutils literal notranslate"><span class="pre">bool</span></code></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-load-bank"><span class="std std-ref">load_bank</span></a>(bank_name: <code class="docutils literal notranslate"><span class="pre">String</span></code>)</p></td>
</tr>
<tr class="row-odd"><td><p><code class="docutils literal notranslate"><span class="pre">bool</span></code></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-load-bank-async"><span class="std std-ref">load_bank_async</span></a>(bank_name: <code class="docutils literal notranslate"><span class="pre">String</span></code>, cookie: <code class="docutils literal notranslate"><span class="pre">Callable</span></code>)</p></td>
</tr>
<tr class="row-even"><td><p><code class="docutils literal notranslate"><span class="pre">bool</span></code></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-load-bank-async-id"><span class="std std-ref">load_bank_async_id</span></a>(bank_id: <code class="docutils literal notranslate"><span class="pre">int</span></code>, cookie: <code class="docutils literal notranslate"><span class="pre">Callable</span></code>)</p></td>
</tr>
<tr class="row-odd"><td><p><code class="docutils literal notranslate"><span class="pre">bool</span></code></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-load-bank-id"><span class="std std-ref">load_bank_id</span></a>(bank_id: <code class="docutils literal notranslate"><span class="pre">int</span></code>)</p></td>
</tr>
<tr class="row-even"><td><p><code class="docutils literal notranslate"><span class="pre">int</span></code></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-post-event"><span class="std std-ref">post_event</span></a>(event_name: <code class="docutils literal notranslate"><span class="pre">String</span></code>, game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>)</p></td>
</tr>
<tr class="row-odd"><td><p><code class="docutils literal notranslate"><span class="pre">int</span></code></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-post-event-callback"><span class="std std-ref">post_event_callback</span></a>(event_name: <code class="docutils literal notranslate"><span class="pre">String</span></code>, flags: AkUtils.AkCallbackType, game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, cookie: <code class="docutils literal notranslate"><span class="pre">Callable</span></code>)</p></td>
</tr>
<tr class="row-even"><td><p><code class="docutils literal notranslate"><span class="pre">int</span></code></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-post-event-id"><span class="std std-ref">post_event_id</span></a>(event_id: <code class="docutils literal notranslate"><span class="pre">int</span></code>, game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>)</p></td>
</tr>
<tr class="row-odd"><td><p><code class="docutils literal notranslate"><span class="pre">int</span></code></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-post-event-id-callback"><span class="std std-ref">post_event_id_callback</span></a>(event_id: <code class="docutils literal notranslate"><span class="pre">int</span></code>, flags: AkUtils.AkCallbackType, game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, cookie: <code class="docutils literal notranslate"><span class="pre">Callable</span></code>)</p></td>
</tr>
<tr class="row-even"><td><p><code class="docutils literal notranslate"><span class="pre">int</span></code></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-post-external-source"><span class="std std-ref">post_external_source</span></a>(event_name: <code class="docutils literal notranslate"><span class="pre">String</span></code>, game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, source_object_name: <code class="docutils literal notranslate"><span class="pre">String</span></code>, filename: <code class="docutils literal notranslate"><span class="pre">String</span></code>, id_codec: AkUtils.AkCodecID)</p></td>
</tr>
<tr class="row-odd"><td><p><code class="docutils literal notranslate"><span class="pre">int</span></code></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-post-external-source-id"><span class="std std-ref">post_external_source_id</span></a>(event_id: <code class="docutils literal notranslate"><span class="pre">int</span></code>, game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, source_object_id: <code class="docutils literal notranslate"><span class="pre">int</span></code>, filename: <code class="docutils literal notranslate"><span class="pre">String</span></code>, id_codec: AkUtils.AkCodecID)</p></td>
</tr>
<tr class="row-even"><td><p><code class="docutils literal notranslate"><span class="pre">int</span></code></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-post-midi-on-event-id"><span class="std std-ref">post_midi_on_event_id</span></a>(event_id: <code class="docutils literal notranslate"><span class="pre">int</span></code>, game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, midi_posts: <span class="xref std std-ref">Array</span>[<code class="docutils literal notranslate"><span class="pre">AkMidiPost</span></code>], absolute_offsets: <code class="docutils literal notranslate"><span class="pre">bool</span></code>)</p></td>
</tr>
<tr class="row-odd"><td><p><code class="docutils literal notranslate"><span class="pre">bool</span></code></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-post-trigger"><span class="std std-ref">post_trigger</span></a>(name: <code class="docutils literal notranslate"><span class="pre">String</span></code>, game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>)</p></td>
</tr>
<tr class="row-even"><td><p><code class="docutils literal notranslate"><span class="pre">bool</span></code></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-post-trigger-id"><span class="std std-ref">post_trigger_id</span></a>(id: <code class="docutils literal notranslate"><span class="pre">int</span></code>, game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>)</p></td>
</tr>
<tr class="row-odd"><td><p><code class="docutils literal notranslate"><span class="pre">bool</span></code></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-register-game-obj"><span class="std std-ref">register_game_obj</span></a>(game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, name: <code class="docutils literal notranslate"><span class="pre">String</span></code>)</p></td>
</tr>
<tr class="row-even"><td><p><code class="docutils literal notranslate"><span class="pre">bool</span></code></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-register-listener"><span class="std std-ref">register_listener</span></a>(game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>)</p></td>
</tr>
<tr class="row-odd"><td><p><code class="docutils literal notranslate"><span class="pre">bool</span></code></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-register-spatial-listener"><span class="std std-ref">register_spatial_listener</span></a>(game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>)</p></td>
</tr>
<tr class="row-even"><td><p><code class="docutils literal notranslate"><span class="pre">bool</span></code></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-remove-game-object-from-room"><span class="std std-ref">remove_game_object_from_room</span></a>(game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>)</p></td>
</tr>
<tr class="row-odd"><td><p><code class="docutils literal notranslate"><span class="pre">bool</span></code></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-remove-geometry"><span class="std std-ref">remove_geometry</span></a>(game_object: <code class="docutils literal notranslate"><span class="pre">Object</span></code>)</p></td>
</tr>
<tr class="row-even"><td><p><code class="docutils literal notranslate"><span class="pre">bool</span></code></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-remove-geometry-instance"><span class="std std-ref">remove_geometry_instance</span></a>(geometry_instance: <code class="docutils literal notranslate"><span class="pre">Object</span></code>)</p></td>
</tr>
<tr class="row-odd"><td><p><code class="docutils literal notranslate"><span class="pre">bool</span></code></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-remove-output"><span class="std std-ref">remove_output</span></a>(output_id: <code class="docutils literal notranslate"><span class="pre">int</span></code>)</p></td>
</tr>
<tr class="row-even"><td><p><code class="docutils literal notranslate"><span class="pre">bool</span></code></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-remove-portal"><span class="std std-ref">remove_portal</span></a>(game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>)</p></td>
</tr>
<tr class="row-odd"><td><p><code class="docutils literal notranslate"><span class="pre">bool</span></code></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-remove-room"><span class="std std-ref">remove_room</span></a>(game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>)</p></td>
</tr>
<tr class="row-even"><td><p><abbr title="No return value.">void</abbr></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-render-audio"><span class="std std-ref">render_audio</span></a>()</p></td>
</tr>
<tr class="row-odd"><td><p><code class="docutils literal notranslate"><span class="pre">bool</span></code></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-reset-distance-probe"><span class="std std-ref">reset_distance_probe</span></a>(listener_game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>)</p></td>
</tr>
<tr class="row-even"><td><p><code class="docutils literal notranslate"><span class="pre">bool</span></code></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-set-2d-position"><span class="std std-ref">set_2d_position</span></a>(game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, transform_2d: <code class="docutils literal notranslate"><span class="pre">Transform2D</span></code>, z_depth: <code class="docutils literal notranslate"><span class="pre">float</span></code>)</p></td>
</tr>
<tr class="row-odd"><td><p><code class="docutils literal notranslate"><span class="pre">bool</span></code></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-set-3d-position"><span class="std std-ref">set_3d_position</span></a>(game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, transform_3d: <code class="docutils literal notranslate"><span class="pre">Transform3D</span></code>)</p></td>
</tr>
<tr class="row-even"><td><p><abbr title="No return value.">void</abbr></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-set-banks-path"><span class="std std-ref">set_banks_path</span></a>(root_output_path: <code class="docutils literal notranslate"><span class="pre">String</span></code>)</p></td>
</tr>
<tr class="row-odd"><td><p><abbr title="No return value.">void</abbr></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-set-current-language"><span class="std std-ref">set_current_language</span></a>(language: <code class="docutils literal notranslate"><span class="pre">String</span></code>)</p></td>
</tr>
<tr class="row-even"><td><p><code class="docutils literal notranslate"><span class="pre">bool</span></code></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-set-distance-probe"><span class="std std-ref">set_distance_probe</span></a>(listener_game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, probe_game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>)</p></td>
</tr>
<tr class="row-odd"><td><p><code class="docutils literal notranslate"><span class="pre">bool</span></code></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-set-early-reflections-aux-send"><span class="std std-ref">set_early_reflections_aux_send</span></a>(game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, aux_id: <code class="docutils literal notranslate"><span class="pre">int</span></code>)</p></td>
</tr>
<tr class="row-even"><td><p><code class="docutils literal notranslate"><span class="pre">bool</span></code></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-set-early-reflections-volume"><span class="std std-ref">set_early_reflections_volume</span></a>(game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, volume: <code class="docutils literal notranslate"><span class="pre">float</span></code>)</p></td>
</tr>
<tr class="row-odd"><td><p><code class="docutils literal notranslate"><span class="pre">bool</span></code></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-set-game-object-aux-send-values"><span class="std std-ref">set_game_object_aux_send_values</span></a>(game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, ak_aux_send_values: <code class="docutils literal notranslate"><span class="pre">Array</span></code>, num_send_values: <code class="docutils literal notranslate"><span class="pre">int</span></code>)</p></td>
</tr>
<tr class="row-even"><td><p><code class="docutils literal notranslate"><span class="pre">bool</span></code></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-set-game-object-in-room"><span class="std std-ref">set_game_object_in_room</span></a>(game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, room: <code class="docutils literal notranslate"><span class="pre">Node</span></code>)</p></td>
</tr>
<tr class="row-odd"><td><p><code class="docutils literal notranslate"><span class="pre">bool</span></code></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-set-game-object-output-bus-volume"><span class="std std-ref">set_game_object_output_bus_volume</span></a>(game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, listener: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, f_control_value: <code class="docutils literal notranslate"><span class="pre">float</span></code>)</p></td>
</tr>
<tr class="row-even"><td><p><code class="docutils literal notranslate"><span class="pre">bool</span></code></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-set-game-object-radius"><span class="std std-ref">set_game_object_radius</span></a>(game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, outer_radius: <code class="docutils literal notranslate"><span class="pre">float</span></code>, inner_radius: <code class="docutils literal notranslate"><span class="pre">float</span></code>)</p></td>
</tr>
<tr class="row-odd"><td><p><code class="docutils literal notranslate"><span class="pre">bool</span></code></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-set-game-object-to-portal-obstruction"><span class="std std-ref">set_game_object_to_portal_obstruction</span></a>(game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, portal: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, obstruction_value: <code class="docutils literal notranslate"><span class="pre">float</span></code>)</p></td>
</tr>
<tr class="row-even"><td><p><code class="docutils literal notranslate"><span class="pre">bool</span></code></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-set-geometry"><span class="std std-ref">set_geometry</span></a>(vertices: <code class="docutils literal notranslate"><span class="pre">Array</span></code>, triangles: <code class="docutils literal notranslate"><span class="pre">Array</span></code>, acoustic_texture: <code class="docutils literal notranslate"><span class="pre">WwiseAcousticTexture</span></code>, transission_loss_value: <code class="docutils literal notranslate"><span class="pre">float</span></code>, game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, enable_diffraction: <code class="docutils literal notranslate"><span class="pre">bool</span></code>, enable_diffraction_on_boundary_edges: <code class="docutils literal notranslate"><span class="pre">bool</span></code>)</p></td>
</tr>
<tr class="row-odd"><td><p><code class="docutils literal notranslate"><span class="pre">bool</span></code></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-set-geometry-instance"><span class="std std-ref">set_geometry_instance</span></a>(associated_geometry: <code class="docutils literal notranslate"><span class="pre">Object</span></code>, transform: <code class="docutils literal notranslate"><span class="pre">Transform3D</span></code>, geometry_instance: <code class="docutils literal notranslate"><span class="pre">Object</span></code>)</p></td>
</tr>
<tr class="row-even"><td><p><code class="docutils literal notranslate"><span class="pre">bool</span></code></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-set-listeners"><span class="std std-ref">set_listeners</span></a>(emtter: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, listener: <code class="docutils literal notranslate"><span class="pre">Node</span></code>)</p></td>
</tr>
<tr class="row-odd"><td><p><code class="docutils literal notranslate"><span class="pre">bool</span></code></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-set-multiple-positions-2d"><span class="std std-ref">set_multiple_positions_2d</span></a>(game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, positions: <span class="xref std std-ref">Array</span>[<code class="docutils literal notranslate"><span class="pre">Transform2D</span></code>], z_depths: <span class="xref std std-ref">Array</span>[<code class="docutils literal notranslate"><span class="pre">float</span></code>], num_positions: <code class="docutils literal notranslate"><span class="pre">int</span></code>, multi_position_type: AkUtils.MultiPositionType)</p></td>
</tr>
<tr class="row-even"><td><p><code class="docutils literal notranslate"><span class="pre">bool</span></code></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-set-multiple-positions-3d"><span class="std std-ref">set_multiple_positions_3d</span></a>(game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, positions: <span class="xref std std-ref">Array</span>[<code class="docutils literal notranslate"><span class="pre">Transform3D</span></code>], num_positions: <code class="docutils literal notranslate"><span class="pre">int</span></code>, multi_position_type: AkUtils.MultiPositionType)</p></td>
</tr>
<tr class="row-odd"><td><p><code class="docutils literal notranslate"><span class="pre">bool</span></code></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-set-object-obstruction-and-occlusion"><span class="std std-ref">set_object_obstruction_and_occlusion</span></a>(game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, listener: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, calculated_obs: <code class="docutils literal notranslate"><span class="pre">float</span></code>, calculated_occ: <code class="docutils literal notranslate"><span class="pre">float</span></code>)</p></td>
</tr>
<tr class="row-even"><td><p><code class="docutils literal notranslate"><span class="pre">bool</span></code></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-set-portal"><span class="std std-ref">set_portal</span></a>(game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, transform: <code class="docutils literal notranslate"><span class="pre">Transform3D</span></code>, extent: <code class="docutils literal notranslate"><span class="pre">Vector3</span></code>, front_room: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, back_room: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, enabled: <code class="docutils literal notranslate"><span class="pre">bool</span></code>)</p></td>
</tr>
<tr class="row-odd"><td><p><code class="docutils literal notranslate"><span class="pre">bool</span></code></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-set-portal-obstruction-and-occlusion"><span class="std std-ref">set_portal_obstruction_and_occlusion</span></a>(portal: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, obstruction_value: <code class="docutils literal notranslate"><span class="pre">float</span></code>, occlusion_value: <code class="docutils literal notranslate"><span class="pre">float</span></code>)</p></td>
</tr>
<tr class="row-even"><td><p><code class="docutils literal notranslate"><span class="pre">bool</span></code></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-set-portal-to-portal-obstruction"><span class="std std-ref">set_portal_to_portal_obstruction</span></a>(portal0: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, portal1: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, obstruction_value: <code class="docutils literal notranslate"><span class="pre">float</span></code>)</p></td>
</tr>
<tr class="row-odd"><td><p><abbr title="No return value.">void</abbr></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-set-random-seed"><span class="std std-ref">set_random_seed</span></a>(seed: <code class="docutils literal notranslate"><span class="pre">int</span></code>)</p></td>
</tr>
<tr class="row-even"><td><p><code class="docutils literal notranslate"><span class="pre">bool</span></code></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-set-room"><span class="std std-ref">set_room</span></a>(game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, aux_bus_id: <code class="docutils literal notranslate"><span class="pre">int</span></code>, reverb_level: <code class="docutils literal notranslate"><span class="pre">float</span></code>, transmission_loss: <code class="docutils literal notranslate"><span class="pre">float</span></code>, front_vector: <code class="docutils literal notranslate"><span class="pre">Vector3</span></code>, up_vector: <code class="docutils literal notranslate"><span class="pre">Vector3</span></code>, keep_registered: <code class="docutils literal notranslate"><span class="pre">bool</span></code>, associated_geometry: <code class="docutils literal notranslate"><span class="pre">Object</span></code>)</p></td>
</tr>
<tr class="row-odd"><td><p><code class="docutils literal notranslate"><span class="pre">bool</span></code></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-set-rtpc-value"><span class="std std-ref">set_rtpc_value</span></a>(name: <code class="docutils literal notranslate"><span class="pre">String</span></code>, value: <code class="docutils literal notranslate"><span class="pre">float</span></code>, game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>)</p></td>
</tr>
<tr class="row-even"><td><p><code class="docutils literal notranslate"><span class="pre">bool</span></code></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-set-rtpc-value-id"><span class="std std-ref">set_rtpc_value_id</span></a>(id: <code class="docutils literal notranslate"><span class="pre">int</span></code>, value: <code class="docutils literal notranslate"><span class="pre">float</span></code>, game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>)</p></td>
</tr>
<tr class="row-odd"><td><p><code class="docutils literal notranslate"><span class="pre">bool</span></code></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-set-state"><span class="std std-ref">set_state</span></a>(state_group: <code class="docutils literal notranslate"><span class="pre">String</span></code>, state_value: <code class="docutils literal notranslate"><span class="pre">String</span></code>)</p></td>
</tr>
<tr class="row-even"><td><p><code class="docutils literal notranslate"><span class="pre">bool</span></code></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-set-state-id"><span class="std std-ref">set_state_id</span></a>(state_group_id: <code class="docutils literal notranslate"><span class="pre">int</span></code>, state_value_id: <code class="docutils literal notranslate"><span class="pre">int</span></code>)</p></td>
</tr>
<tr class="row-odd"><td><p><code class="docutils literal notranslate"><span class="pre">bool</span></code></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-set-switch"><span class="std std-ref">set_switch</span></a>(switch_group: <code class="docutils literal notranslate"><span class="pre">String</span></code>, switch_value: <code class="docutils literal notranslate"><span class="pre">String</span></code>, game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>)</p></td>
</tr>
<tr class="row-even"><td><p><code class="docutils literal notranslate"><span class="pre">bool</span></code></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-set-switch-id"><span class="std std-ref">set_switch_id</span></a>(switch_group_id: <code class="docutils literal notranslate"><span class="pre">int</span></code>, switch_value_id: <code class="docutils literal notranslate"><span class="pre">int</span></code>, game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>)</p></td>
</tr>
<tr class="row-odd"><td><p><abbr title="No return value.">void</abbr></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-shutdown"><span class="std std-ref">shutdown</span></a>()</p></td>
</tr>
<tr class="row-even"><td><p><abbr title="No return value.">void</abbr></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-stop-all"><span class="std std-ref">stop_all</span></a>(game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code> = null)</p></td>
</tr>
<tr class="row-odd"><td><p><abbr title="No return value.">void</abbr></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-stop-event"><span class="std std-ref">stop_event</span></a>(playing_id: <code class="docutils literal notranslate"><span class="pre">int</span></code>, fade_time: <code class="docutils literal notranslate"><span class="pre">int</span></code>, interpolation: AkUtils.AkCurveInterpolation)</p></td>
</tr>
<tr class="row-even"><td><p><code class="docutils literal notranslate"><span class="pre">bool</span></code></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-stop-midi-on-event-id"><span class="std std-ref">stop_midi_on_event_id</span></a>(event_id: <code class="docutils literal notranslate"><span class="pre">int</span></code>, game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>)</p></td>
</tr>
<tr class="row-odd"><td><p><code class="docutils literal notranslate"><span class="pre">bool</span></code></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-suspend"><span class="std std-ref">suspend</span></a>(render_anyway: <code class="docutils literal notranslate"><span class="pre">bool</span></code>)</p></td>
</tr>
<tr class="row-even"><td><p><code class="docutils literal notranslate"><span class="pre">bool</span></code></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-unload-bank"><span class="std std-ref">unload_bank</span></a>(bank_name: <code class="docutils literal notranslate"><span class="pre">String</span></code>)</p></td>
</tr>
<tr class="row-odd"><td><p><code class="docutils literal notranslate"><span class="pre">bool</span></code></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-unload-bank-async"><span class="std std-ref">unload_bank_async</span></a>(bank_name: <code class="docutils literal notranslate"><span class="pre">String</span></code>, cookie: <code class="docutils literal notranslate"><span class="pre">Callable</span></code>)</p></td>
</tr>
<tr class="row-even"><td><p><code class="docutils literal notranslate"><span class="pre">bool</span></code></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-unload-bank-async-id"><span class="std std-ref">unload_bank_async_id</span></a>(bank_id: <code class="docutils literal notranslate"><span class="pre">int</span></code>, cookie: <code class="docutils literal notranslate"><span class="pre">Callable</span></code>)</p></td>
</tr>
<tr class="row-odd"><td><p><code class="docutils literal notranslate"><span class="pre">bool</span></code></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-unload-bank-id"><span class="std std-ref">unload_bank_id</span></a>(bank_id: <code class="docutils literal notranslate"><span class="pre">int</span></code>)</p></td>
</tr>
<tr class="row-even"><td><p><code class="docutils literal notranslate"><span class="pre">bool</span></code></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-unregister-game-obj"><span class="std std-ref">unregister_game_obj</span></a>(game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>)</p></td>
</tr>
<tr class="row-odd"><td><p><code class="docutils literal notranslate"><span class="pre">bool</span></code></p></td>
<td><p><a class="reference internal" href="#class-wwise-method-wakeup-from-suspend"><span class="std std-ref">wakeup_from_suspend</span></a>()</p></td>
</tr>
</tbody>
</table>
</section>
<hr class="classref-section-separator docutils" />
<section class="classref-descriptions-group" id="method-descriptions">
<h3>Method Descriptions<a class="headerlink" href="#method-descriptions" title="Link to this heading">¶</a></h3>
<p class="classref-method" id="class-wwise-method-add-output"><code class="docutils literal notranslate"><span class="pre">bool</span></code> <strong>add_output</strong>(share_set: <code class="docutils literal notranslate"><span class="pre">String</span></code>, output_id: <code class="docutils literal notranslate"><span class="pre">int</span></code>) <a class="reference internal" href="#class-wwise-method-add-output"><span class="std std-ref">🔗</span></a></p>
<p>Adds an output with the given <code class="docutils literal notranslate"><span class="pre">share_set</span></code> and <code class="docutils literal notranslate"><span class="pre">output_id</span></code> to the sound engine.</p>
<p>Calls <code class="docutils literal notranslate"><span class="pre">AK::SoundEngine::AddOutput</span></code>.</p>
<p>Returns <code class="docutils literal notranslate"><span class="pre">true</span></code> if adding the output succeeded.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwise-method-execute-action-on-event-id"><code class="docutils literal notranslate"><span class="pre">bool</span></code> <strong>execute_action_on_event_id</strong>(event_id: <code class="docutils literal notranslate"><span class="pre">int</span></code>, action_type: AkUtils.AkActionOnEventType, game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, transition_duration: <code class="docutils literal notranslate"><span class="pre">int</span></code> = 0, fade_curve: AkUtils.AkCurveInterpolation = 4, playing_id: <code class="docutils literal notranslate"><span class="pre">int</span></code> = 0) <a class="reference internal" href="#class-wwise-method-execute-action-on-event-id"><span class="std std-ref">🔗</span></a></p>
<p>Executes an action on all nodes that are referenced in the specified event in an action of type play.</p>
<p>Calls <code class="docutils literal notranslate"><span class="pre">AK::SoundEngine::ExecuteActionOnEvent</span></code>.</p>
<p>Returns <code class="docutils literal notranslate"><span class="pre">true</span></code> if executing the action succeeded.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwise-method-get-playing-segment-info"><code class="docutils literal notranslate"><span class="pre">Dictionary</span></code> <strong>get_playing_segment_info</strong>(playing_id: <code class="docutils literal notranslate"><span class="pre">int</span></code>, extrapolate: <code class="docutils literal notranslate"><span class="pre">bool</span></code>) <a class="reference internal" href="#class-wwise-method-get-playing-segment-info"><span class="std std-ref">🔗</span></a></p>
<p>Queries information on the active segment of a music object that is playing, associated with the given <code class="docutils literal notranslate"><span class="pre">playing_id</span></code>, obtained from <a class="reference internal" href="#class-wwise-method-post-event-callback"><span class="std std-ref">post_event_callback</span></a> or <a class="reference internal" href="#class-wwise-method-post-event-id-callback"><span class="std std-ref">post_event_id_callback</span></a>.</p>
<p>You need to pass the <span class="xref std std-ref">AkUtils.AK_EnableGetMusicPlayPosition</span> flag to the <code class="docutils literal notranslate"><span class="pre">post_event_callback_*</span></code> functions to use this method.</p>
<p>Calls <code class="docutils literal notranslate"><span class="pre">AK::MusicEngine::GetPlayingSegmentInfo</span></code>.</p>
<p>Returns a Dictionary with the segment info.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwise-method-get-rtpc-value"><code class="docutils literal notranslate"><span class="pre">float</span></code> <strong>get_rtpc_value</strong>(name: <code class="docutils literal notranslate"><span class="pre">String</span></code>, game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>) <a class="reference internal" href="#class-wwise-method-get-rtpc-value"><span class="std std-ref">🔗</span></a></p>
<p>Gets the RTPC value with the given <code class="docutils literal notranslate"><span class="pre">name</span></code> of the <code class="docutils literal notranslate"><span class="pre">game_object</span></code>.</p>
<p>Pass <code class="docutils literal notranslate"><span class="pre">null</span></code> to <code class="docutils literal notranslate"><span class="pre">game_object</span></code> to get a global RTPC value.</p>
<p>Calls <code class="docutils literal notranslate"><span class="pre">AK::SoundEngine::Query::GetRTPCValue</span></code>.</p>
<p>Returns the RTPC value if succeeded, 1.0f (INVALID_RTPC_VALUE) if failed.</p>
<p><strong>Warning:</strong> This function may stall for several milliseconds before returning, as it cannot run while the main sound engine tick is active. It is not recommended to use this in a release export.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwise-method-get-rtpc-value-id"><code class="docutils literal notranslate"><span class="pre">float</span></code> <strong>get_rtpc_value_id</strong>(id: <code class="docutils literal notranslate"><span class="pre">int</span></code>, game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>) <a class="reference internal" href="#class-wwise-method-get-rtpc-value-id"><span class="std std-ref">🔗</span></a></p>
<p>Gets the RTPC value with the given <code class="docutils literal notranslate"><span class="pre">id</span></code> of the <code class="docutils literal notranslate"><span class="pre">game_object</span></code>.</p>
<p>Pass <code class="docutils literal notranslate"><span class="pre">null</span></code> to <code class="docutils literal notranslate"><span class="pre">game_object</span></code> to get a global RTPC value.</p>
<p>Calls <code class="docutils literal notranslate"><span class="pre">AK::SoundEngine::Query::GetRTPCValue</span></code>.</p>
<p>Returns the RTPC value if succeeded, 1.0f (INVALID_RTPC_VALUE) if failed.</p>
<p><strong>Warning:</strong> This function may stall for several milliseconds before returning, as it cannot run while the main sound engine tick is active. It is not recommended to use this in a release export.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwise-method-get-sample-tick"><code class="docutils literal notranslate"><span class="pre">int</span></code> <strong>get_sample_tick</strong>() <a class="reference internal" href="#class-wwise-method-get-sample-tick"><span class="std std-ref">🔗</span></a></p>
<p>Obtains the current audio output sample tick. This corresponds to the number of sapmles produced by the sound engine since initialization.</p>
<p>Calls <code class="docutils literal notranslate"><span class="pre">AK::SoundEngine::GetSampleTick</span></code>.</p>
<p>Return the sample count.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwise-method-get-source-play-position"><code class="docutils literal notranslate"><span class="pre">int</span></code> <strong>get_source_play_position</strong>(playing_id: <code class="docutils literal notranslate"><span class="pre">int</span></code>, extrapolate: <code class="docutils literal notranslate"><span class="pre">bool</span></code>) <a class="reference internal" href="#class-wwise-method-get-source-play-position"><span class="std std-ref">🔗</span></a></p>
<p>Gets the current position of the source associated with the given <code class="docutils literal notranslate"><span class="pre">playing_id</span></code>, obtained from <a class="reference internal" href="#class-wwise-method-post-event-callback"><span class="std std-ref">post_event_callback</span></a> or <a class="reference internal" href="#class-wwise-method-post-event-id-callback"><span class="std std-ref">post_event_id_callback</span></a>.</p>
<p>You need to pass the <span class="xref std std-ref">AkUtils.AK_EnableGetSourcePlayPosition</span> flag to the <code class="docutils literal notranslate"><span class="pre">post_event_callback_*</span></code> functions to use this method.</p>
<p>Calls <code class="docutils literal notranslate"><span class="pre">AK::SoundEngine::GetSourcePlayPosition</span></code>.</p>
<p>Returns the current position of the source if succeeded, 0 if failed.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwise-method-init"><abbr title="No return value.">void</abbr> <strong>init</strong>() <a class="reference internal" href="#class-wwise-method-init"><span class="std std-ref">🔗</span></a></p>
<p>Initializes the Wwise sound engine. This is automatically called by the WwiseRuntimeManager autoload singleton at the start of each game.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwise-method-is-initialized"><code class="docutils literal notranslate"><span class="pre">bool</span></code> <strong>is_initialized</strong>() <a class="reference internal" href="#class-wwise-method-is-initialized"><span class="std std-ref">🔗</span></a></p>
<p>Returns <code class="docutils literal notranslate"><span class="pre">true</span></code> if the Wwise sound engine is initialized. Otherwise, it returns <code class="docutils literal notranslate"><span class="pre">false</span></code>.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwise-method-load-bank"><code class="docutils literal notranslate"><span class="pre">bool</span></code> <strong>load_bank</strong>(bank_name: <code class="docutils literal notranslate"><span class="pre">String</span></code>) <a class="reference internal" href="#class-wwise-method-load-bank"><span class="std std-ref">🔗</span></a></p>
<p>Loads a SoundBank with the specified <code class="docutils literal notranslate"><span class="pre">bank_name</span></code> synchronously.</p>
<p>Calls <code class="docutils literal notranslate"><span class="pre">AK::SoundEngine::LoadBank</span></code>.</p>
<p>Returns <code class="docutils literal notranslate"><span class="pre">true</span></code> if the SoundBank was loaded successfully.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwise-method-load-bank-async"><code class="docutils literal notranslate"><span class="pre">bool</span></code> <strong>load_bank_async</strong>(bank_name: <code class="docutils literal notranslate"><span class="pre">String</span></code>, cookie: <code class="docutils literal notranslate"><span class="pre">Callable</span></code>) <a class="reference internal" href="#class-wwise-method-load-bank-async"><span class="std std-ref">🔗</span></a></p>
<p>Loads a Bank with the given <code class="docutils literal notranslate"><span class="pre">bank_name</span></code> asynchronously.</p>
<p>Calls <code class="docutils literal notranslate"><span class="pre">AK::SoundEngine::LoadBank</span></code>.</p>
<p>Returns <code class="docutils literal notranslate"><span class="pre">true</span></code> if the SoundBank loading request succeeded.</p>
<p>Example:</p>
<div class="highlight-default notranslate"><div class="highlight"><pre><span></span><span class="n">func</span> <span class="n">_enter_tree</span><span class="p">()</span> <span class="o">-&gt;</span> <span class="n">void</span><span class="p">:</span>
    <span class="n">Wwise</span><span class="o">.</span><span class="n">load_bank_async</span><span class="p">(</span><span class="s2">&quot;UserDefinedSoundBank&quot;</span><span class="p">,</span> <span class="n">_bank_callback</span><span class="p">)</span>

<span class="n">func</span> <span class="n">_bank_callback</span><span class="p">(</span><span class="n">data</span><span class="p">:</span> <span class="n">Dictionary</span><span class="p">):</span>
    <span class="nb">print</span><span class="p">(</span><span class="n">data</span><span class="p">)</span>
    <span class="c1"># { &quot;bank_id&quot;: 3291379323, &quot;result&quot;: 1 }</span>
</pre></div>
</div>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwise-method-load-bank-async-id"><code class="docutils literal notranslate"><span class="pre">bool</span></code> <strong>load_bank_async_id</strong>(bank_id: <code class="docutils literal notranslate"><span class="pre">int</span></code>, cookie: <code class="docutils literal notranslate"><span class="pre">Callable</span></code>) <a class="reference internal" href="#class-wwise-method-load-bank-async-id"><span class="std std-ref">🔗</span></a></p>
<p>Loads a Bank with the given <code class="docutils literal notranslate"><span class="pre">bank_id</span></code> asynchronously.</p>
<p>Calls <code class="docutils literal notranslate"><span class="pre">AK::SoundEngine::LoadBank</span></code>.</p>
<p>Returns <code class="docutils literal notranslate"><span class="pre">true</span></code> if the SoundBank loading request succeeded.</p>
<p>Example:</p>
<div class="highlight-default notranslate"><div class="highlight"><pre><span></span><span class="n">func</span> <span class="n">_enter_tree</span><span class="p">()</span> <span class="o">-&gt;</span> <span class="n">void</span><span class="p">:</span>
    <span class="n">Wwise</span><span class="o">.</span><span class="n">load_bank_async_id</span><span class="p">(</span><span class="n">AK</span><span class="o">.</span><span class="n">BANKS</span><span class="o">.</span><span class="n">USER_DEFINED_SOUNDBANK</span><span class="p">,</span> <span class="n">_bank_callback</span><span class="p">)</span>

<span class="n">func</span> <span class="n">_bank_callback</span><span class="p">(</span><span class="n">data</span><span class="p">:</span> <span class="n">Dictionary</span><span class="p">):</span>
    <span class="nb">print</span><span class="p">(</span><span class="n">data</span><span class="p">)</span>
    <span class="c1"># { &quot;bank_id&quot;: 3291379323, &quot;result&quot;: 1 }</span>
</pre></div>
</div>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwise-method-load-bank-id"><code class="docutils literal notranslate"><span class="pre">bool</span></code> <strong>load_bank_id</strong>(bank_id: <code class="docutils literal notranslate"><span class="pre">int</span></code>) <a class="reference internal" href="#class-wwise-method-load-bank-id"><span class="std std-ref">🔗</span></a></p>
<p>Loads a SoundBank with the specified <code class="docutils literal notranslate"><span class="pre">bank_id</span></code> synchronously.</p>
<p>Calls <code class="docutils literal notranslate"><span class="pre">AK::SoundEngine::LoadBank</span></code>.</p>
<p>Returns <code class="docutils literal notranslate"><span class="pre">true</span></code> if the SoundBank was loaded successfully.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwise-method-post-event"><code class="docutils literal notranslate"><span class="pre">int</span></code> <strong>post_event</strong>(event_name: <code class="docutils literal notranslate"><span class="pre">String</span></code>, game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>) <a class="reference internal" href="#class-wwise-method-post-event"><span class="std std-ref">🔗</span></a></p>
<p>Posts an Event with the given <code class="docutils literal notranslate"><span class="pre">event_name</span></code> on the given <code class="docutils literal notranslate"><span class="pre">game_object</span></code> to the sound engine.</p>
<p>Calls <code class="docutils literal notranslate"><span class="pre">AK::SoundEngine::PostEvent</span></code>.</p>
<p>Returns the <code class="docutils literal notranslate"><span class="pre">PlayingID</span></code> of the Event that has been posted, or <code class="docutils literal notranslate"><span class="pre">0</span></code> if posting the Event failed.</p>
<p><strong>Note:</strong> Make sure you added or registered an AkListener before trying to post the Event.</p>
<p><strong>Warning:</strong> This function will only work if the Event was added to a user-defined SoundBank. Alternatively, export a <a class="reference internal" href="index.html#class-wwiseevent"><span class="std std-ref">WwiseEvent</span></a> and pass its <code class="docutils literal notranslate"><span class="pre">name</span></code> property to the function.</p>
<p>Example:</p>
<div class="highlight-default notranslate"><div class="highlight"><pre><span></span><span class="n">func</span> <span class="n">_ready</span><span class="p">()</span> <span class="o">-&gt;</span> <span class="n">void</span><span class="p">:</span>
    <span class="n">Wwise</span><span class="o">.</span><span class="n">post_event</span><span class="p">(</span><span class="s2">&quot;Music&quot;</span><span class="p">,</span> <span class="bp">self</span><span class="p">)</span>
</pre></div>
</div>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwise-method-post-event-callback"><code class="docutils literal notranslate"><span class="pre">int</span></code> <strong>post_event_callback</strong>(event_name: <code class="docutils literal notranslate"><span class="pre">String</span></code>, flags: AkUtils.AkCallbackType, game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, cookie: <code class="docutils literal notranslate"><span class="pre">Callable</span></code>) <a class="reference internal" href="#class-wwise-method-post-event-callback"><span class="std std-ref">🔗</span></a></p>
<p>Posts an Event with the given <code class="docutils literal notranslate"><span class="pre">event_name</span></code> on the given <code class="docutils literal notranslate"><span class="pre">game_object</span></code> to the sound engine.</p>
<p>Calls <code class="docutils literal notranslate"><span class="pre">AK::SoundEngine::PostEvent</span></code>.</p>
<p>Returns the <code class="docutils literal notranslate"><span class="pre">PlayingID</span></code> of the Event that has been posted, or <code class="docutils literal notranslate"><span class="pre">0</span></code> if posting the Event failed.</p>
<p><strong>Note:</strong> Make sure you added or registered an AkListener before trying to post the Event.</p>
<p><strong>Warning:</strong> This function will only work if the Event was added to a user-defined SoundBank. Alternatively, export a <a class="reference internal" href="index.html#class-wwiseevent"><span class="std std-ref">WwiseEvent</span></a> and pass its <code class="docutils literal notranslate"><span class="pre">name</span></code> property to the function.</p>
<p>Example:</p>
<div class="highlight-default notranslate"><div class="highlight"><pre><span></span><span class="n">func</span> <span class="n">_ready</span><span class="p">()</span> <span class="o">-&gt;</span> <span class="n">void</span><span class="p">:</span>
    <span class="n">Wwise</span><span class="o">.</span><span class="n">post_event_callback</span><span class="p">(</span><span class="s2">&quot;Music&quot;</span><span class="p">,</span> <span class="n">AkUtils</span><span class="o">.</span><span class="n">AK_END_OF_EVENT</span><span class="p">,</span> <span class="bp">self</span><span class="p">,</span> <span class="n">_on_end_of_event</span><span class="p">)</span>

<span class="n">func</span> <span class="n">_on_end_of_event</span><span class="p">(</span><span class="n">data</span><span class="p">:</span> <span class="n">Dictionary</span><span class="p">)</span> <span class="o">-&gt;</span> <span class="n">void</span><span class="p">:</span>
    <span class="nb">print</span><span class="p">(</span><span class="n">data</span><span class="p">)</span>
</pre></div>
</div>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwise-method-post-event-id"><code class="docutils literal notranslate"><span class="pre">int</span></code> <strong>post_event_id</strong>(event_id: <code class="docutils literal notranslate"><span class="pre">int</span></code>, game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>) <a class="reference internal" href="#class-wwise-method-post-event-id"><span class="std std-ref">🔗</span></a></p>
<p>Posts an Event with the given <code class="docutils literal notranslate"><span class="pre">event_id</span></code> on the given <code class="docutils literal notranslate"><span class="pre">game_object</span></code> to the sound engine.</p>
<p>Calls <code class="docutils literal notranslate"><span class="pre">AK::SoundEngine::PostEvent</span></code>.</p>
<p>Returns the <code class="docutils literal notranslate"><span class="pre">PlayingID</span></code> of the Event that has been posted, or <code class="docutils literal notranslate"><span class="pre">0</span></code> if posting the Event failed.</p>
<p><strong>Note:</strong> Make sure you added or registered an AkListener before trying to post the Event.</p>
<p><strong>Warning:</strong> This function will only work if the Event was added to a user-defined SoundBank. Alternatively, export a <a class="reference internal" href="index.html#class-wwiseevent"><span class="std std-ref">WwiseEvent</span></a> and pass its <code class="docutils literal notranslate"><span class="pre">id</span></code> property to the function.</p>
<p>Example:</p>
<div class="highlight-default notranslate"><div class="highlight"><pre><span></span><span class="n">func</span> <span class="n">_ready</span><span class="p">()</span> <span class="o">-&gt;</span> <span class="n">void</span><span class="p">:</span>
    <span class="n">Wwise</span><span class="o">.</span><span class="n">post_event_id</span><span class="p">(</span><span class="n">AK</span><span class="o">.</span><span class="n">EVENTS</span><span class="o">.</span><span class="n">MUSIC</span><span class="p">,</span> <span class="bp">self</span><span class="p">)</span>
</pre></div>
</div>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwise-method-post-event-id-callback"><code class="docutils literal notranslate"><span class="pre">int</span></code> <strong>post_event_id_callback</strong>(event_id: <code class="docutils literal notranslate"><span class="pre">int</span></code>, flags: AkUtils.AkCallbackType, game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, cookie: <code class="docutils literal notranslate"><span class="pre">Callable</span></code>) <a class="reference internal" href="#class-wwise-method-post-event-id-callback"><span class="std std-ref">🔗</span></a></p>
<p>Posts an Event with the given <code class="docutils literal notranslate"><span class="pre">event_id</span></code> on the given <code class="docutils literal notranslate"><span class="pre">game_object</span></code> to the sound engine.</p>
<p>Calls <code class="docutils literal notranslate"><span class="pre">AK::SoundEngine::PostEvent</span></code>.</p>
<p>Returns the <code class="docutils literal notranslate"><span class="pre">PlayingID</span></code> of the Event that has been posted, or <code class="docutils literal notranslate"><span class="pre">0</span></code> if posting the Event failed.</p>
<p><strong>Note:</strong> Make sure you added or registered an AkListener before trying to post the Event.</p>
<p><strong>Warning:</strong> This function will only work if the Event was added to a user-defined SoundBank. Alternatively, export a <a class="reference internal" href="index.html#class-wwiseevent"><span class="std std-ref">WwiseEvent</span></a> and pass its <code class="docutils literal notranslate"><span class="pre">id</span></code> property to the function.</p>
<p>Example:</p>
<div class="highlight-default notranslate"><div class="highlight"><pre><span></span><span class="n">func</span> <span class="n">_ready</span><span class="p">()</span> <span class="o">-&gt;</span> <span class="n">void</span><span class="p">:</span>
    <span class="n">Wwise</span><span class="o">.</span><span class="n">post_event_id_callback</span><span class="p">(</span><span class="n">AK</span><span class="o">.</span><span class="n">EVENTS</span><span class="o">.</span><span class="n">MUSIC</span><span class="p">,</span> <span class="n">AkUtils</span><span class="o">.</span><span class="n">AK_END_OF_EVENT</span><span class="p">,</span> <span class="bp">self</span><span class="p">,</span> <span class="n">_on_end_of_event</span><span class="p">)</span>

<span class="n">func</span> <span class="n">_on_end_of_event</span><span class="p">(</span><span class="n">data</span><span class="p">:</span> <span class="n">Dictionary</span><span class="p">)</span> <span class="o">-&gt;</span> <span class="n">void</span><span class="p">:</span>
    <span class="nb">print</span><span class="p">(</span><span class="n">data</span><span class="p">)</span>
</pre></div>
</div>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwise-method-post-external-source"><code class="docutils literal notranslate"><span class="pre">int</span></code> <strong>post_external_source</strong>(event_name: <code class="docutils literal notranslate"><span class="pre">String</span></code>, game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, source_object_name: <code class="docutils literal notranslate"><span class="pre">String</span></code>, filename: <code class="docutils literal notranslate"><span class="pre">String</span></code>, id_codec: AkUtils.AkCodecID) <a class="reference internal" href="#class-wwise-method-post-external-source"><span class="std std-ref">🔗</span></a></p>
<p>Posts an Event with the given <code class="docutils literal notranslate"><span class="pre">event_name</span></code> with an External Source on the <code class="docutils literal notranslate"><span class="pre">game_object</span></code>.</p>
<p><code class="docutils literal notranslate"><span class="pre">source_object_name</span></code> is the Wwise External Source SFX name added through the Contents Editor in the Authoring Application.</p>
<p><code class="docutils literal notranslate"><span class="pre">filename</span></code> refers to the relative file path of the external source specified in the Output Path of the External Sources settings in the Authoring Application.</p>
<p>Pass the <code class="docutils literal notranslate"><span class="pre">AkCodecID</span></code> value defined in <code class="docutils literal notranslate"><span class="pre">AkUtils</span></code> class to <code class="docutils literal notranslate"><span class="pre">id_codec</span></code>.</p>
<p>Calls <code class="docutils literal notranslate"><span class="pre">AK::SoundEngine::PostEvent</span></code>.</p>
<p>Returns the <code class="docutils literal notranslate"><span class="pre">PlayingID</span></code> of the Event posted, or <code class="docutils literal notranslate"><span class="pre">0</span></code> if posting the Event failed.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwise-method-post-external-source-id"><code class="docutils literal notranslate"><span class="pre">int</span></code> <strong>post_external_source_id</strong>(event_id: <code class="docutils literal notranslate"><span class="pre">int</span></code>, game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, source_object_id: <code class="docutils literal notranslate"><span class="pre">int</span></code>, filename: <code class="docutils literal notranslate"><span class="pre">String</span></code>, id_codec: AkUtils.AkCodecID) <a class="reference internal" href="#class-wwise-method-post-external-source-id"><span class="std std-ref">🔗</span></a></p>
<p>Posts an Event with the given <code class="docutils literal notranslate"><span class="pre">event_id</span></code> with an External Source on the <code class="docutils literal notranslate"><span class="pre">game_object</span></code>.</p>
<p><code class="docutils literal notranslate"><span class="pre">source_object_id</span></code> is the Wwise External Source SFX ID added through the Contents Editor in the Authoring Application.</p>
<p><code class="docutils literal notranslate"><span class="pre">filename</span></code> refers to the relative file path of the external source specified in the Output Path of the External Sources settings in the Authoring Application.</p>
<p>Pass the <code class="docutils literal notranslate"><span class="pre">AkCodecID</span></code> value defined in <code class="docutils literal notranslate"><span class="pre">AkUtils</span></code> class to <code class="docutils literal notranslate"><span class="pre">id_codec</span></code>.</p>
<p>Calls <code class="docutils literal notranslate"><span class="pre">AK::SoundEngine::PostEvent</span></code>.</p>
<p>Returns the <code class="docutils literal notranslate"><span class="pre">PlayingID</span></code> of the Event posted, or <code class="docutils literal notranslate"><span class="pre">0</span></code> if posting the Event failed.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwise-method-post-midi-on-event-id"><code class="docutils literal notranslate"><span class="pre">int</span></code> <strong>post_midi_on_event_id</strong>(event_id: <code class="docutils literal notranslate"><span class="pre">int</span></code>, game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, midi_posts: <span class="xref std std-ref">Array</span>[<code class="docutils literal notranslate"><span class="pre">AkMidiPost</span></code>], absolute_offsets: <code class="docutils literal notranslate"><span class="pre">bool</span></code>) <a class="reference internal" href="#class-wwise-method-post-midi-on-event-id"><span class="std std-ref">🔗</span></a></p>
<p>Posts a set of MIDI events to the sound engine for the given <code class="docutils literal notranslate"><span class="pre">event_id</span></code> on the specified <code class="docutils literal notranslate"><span class="pre">game_object</span></code>.</p>
<p>Uses the provided <code class="docutils literal notranslate"><span class="pre">midi_posts</span></code> array to send MIDI messages (e.g., note on/off, control changes), optionally using absolute offsets when <code class="docutils literal notranslate"><span class="pre">absolute_offsets</span></code> is <code class="docutils literal notranslate"><span class="pre">true</span></code>.</p>
<p>Returns the <code class="docutils literal notranslate"><span class="pre">PlayingID</span></code> of the Event posted, or <code class="docutils literal notranslate"><span class="pre">0</span></code> if posting the Event failed.</p>
<p><strong>Warning:</strong> This function will only work if the Event was added to a user-defined SoundBank. Alternatively, export a <a class="reference internal" href="index.html#class-wwiseevent"><span class="std std-ref">WwiseEvent</span></a> and pass its <code class="docutils literal notranslate"><span class="pre">id</span></code> property to the function.</p>
<p>Example:</p>
<div class="highlight-default notranslate"><div class="highlight"><pre><span></span><span class="n">var</span> <span class="n">midi_array</span><span class="p">:</span><span class="n">Array</span><span class="p">[</span><span class="n">AkMidiPost</span><span class="p">]</span>
<span class="n">var</span> <span class="n">m1</span><span class="p">:</span> <span class="n">AkMidiPost</span> <span class="o">=</span> <span class="n">AkMidiPost</span><span class="o">.</span><span class="n">new</span><span class="p">()</span>
<span class="n">m1</span><span class="o">.</span><span class="n">by_type</span> <span class="o">=</span> <span class="n">AkMidiPost</span><span class="o">.</span><span class="n">MIDI_EVENT_TYPE_NOTE_ON</span>
<span class="n">m1</span><span class="o">.</span><span class="n">by_note</span> <span class="o">=</span> <span class="mi">42</span>
<span class="n">m1</span><span class="o">.</span><span class="n">u_offset</span> <span class="o">=</span> <span class="mi">0</span>
<span class="n">midi_array</span><span class="o">.</span><span class="n">push_back</span><span class="p">(</span><span class="n">m1</span><span class="p">)</span>

<span class="n">Wwise</span><span class="o">.</span><span class="n">post_midi_on_event_id</span><span class="p">(</span><span class="n">AK</span><span class="o">.</span><span class="n">EVENTS</span><span class="o">.</span><span class="n">MUSIC</span><span class="p">,</span> <span class="bp">self</span><span class="p">,</span> <span class="n">midi_array</span><span class="p">,</span> <span class="n">false</span><span class="p">)</span>
</pre></div>
</div>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwise-method-post-trigger"><code class="docutils literal notranslate"><span class="pre">bool</span></code> <strong>post_trigger</strong>(name: <code class="docutils literal notranslate"><span class="pre">String</span></code>, game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>) <a class="reference internal" href="#class-wwise-method-post-trigger"><span class="std std-ref">🔗</span></a></p>
<p>Posts a Trigger with the given <code class="docutils literal notranslate"><span class="pre">name</span></code> on the given <code class="docutils literal notranslate"><span class="pre">game_object</span></code>.</p>
<p>Calls <code class="docutils literal notranslate"><span class="pre">AK::SoundEngine::PostTrigger</span></code>.</p>
<p>Returns <code class="docutils literal notranslate"><span class="pre">true</span></code> if posting the Trigger succeeded.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwise-method-post-trigger-id"><code class="docutils literal notranslate"><span class="pre">bool</span></code> <strong>post_trigger_id</strong>(id: <code class="docutils literal notranslate"><span class="pre">int</span></code>, game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>) <a class="reference internal" href="#class-wwise-method-post-trigger-id"><span class="std std-ref">🔗</span></a></p>
<p>Posts a Trigger with the given <code class="docutils literal notranslate"><span class="pre">id</span></code> on the given <code class="docutils literal notranslate"><span class="pre">game_object</span></code>.</p>
<p>Calls <code class="docutils literal notranslate"><span class="pre">AK::SoundEngine::PostTrigger</span></code>.</p>
<p>Returns <code class="docutils literal notranslate"><span class="pre">true</span></code> if posting the Trigger succeeded.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwise-method-register-game-obj"><code class="docutils literal notranslate"><span class="pre">bool</span></code> <strong>register_game_obj</strong>(game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, name: <code class="docutils literal notranslate"><span class="pre">String</span></code>) <a class="reference internal" href="#class-wwise-method-register-game-obj"><span class="std std-ref">🔗</span></a></p>
<p>Registers a GameObject with the given <code class="docutils literal notranslate"><span class="pre">game_object</span></code> and <code class="docutils literal notranslate"><span class="pre">name</span></code>.</p>
<p><code class="docutils literal notranslate"><span class="pre">Calls</span> <span class="pre">[code</span></code>AK::SoundEngine::RegisterGameObj<a href="#id1"><span class="problematic" id="id2">``</span></a>.</p>
<p>Returns [code]true`` if registering the GameObject succeeded.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwise-method-register-listener"><code class="docutils literal notranslate"><span class="pre">bool</span></code> <strong>register_listener</strong>(game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>) <a class="reference internal" href="#class-wwise-method-register-listener"><span class="std std-ref">🔗</span></a></p>
<p>Registers a Listener with the given <code class="docutils literal notranslate"><span class="pre">game_object</span></code>.</p>
<p>Returns <code class="docutils literal notranslate"><span class="pre">true</span></code> if registering the Listener succeeded.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwise-method-register-spatial-listener"><code class="docutils literal notranslate"><span class="pre">bool</span></code> <strong>register_spatial_listener</strong>(game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>) <a class="reference internal" href="#class-wwise-method-register-spatial-listener"><span class="std std-ref">🔗</span></a></p>
<p>Registers a Spatial Audio Listener with the given <code class="docutils literal notranslate"><span class="pre">game_object</span></code>.</p>
<p>Calls <code class="docutils literal notranslate"><span class="pre">AK::SpatialAudio::RegisterListener</span></code>.</p>
<p>Returns <code class="docutils literal notranslate"><span class="pre">true</span></code> if registering the Listener succeeded.</p>
<p><strong>Note:</strong> There can be only one Spatial Audio Listener registered at any given time.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwise-method-remove-game-object-from-room"><code class="docutils literal notranslate"><span class="pre">bool</span></code> <strong>remove_game_object_from_room</strong>(game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>) <a class="reference internal" href="#class-wwise-method-remove-game-object-from-room"><span class="std std-ref">🔗</span></a></p>
<p>Removes the given <code class="docutils literal notranslate"><span class="pre">game_object</span></code> from any Room.</p>
<p>Calls <code class="docutils literal notranslate"><span class="pre">AK::SpatialAudio::SetGameObjectInRoom</span></code>.</p>
<p>Returns <code class="docutils literal notranslate"><span class="pre">true</span></code> if removing the <code class="docutils literal notranslate"><span class="pre">game_object</span></code> from a Room succeeded.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwise-method-remove-geometry"><code class="docutils literal notranslate"><span class="pre">bool</span></code> <strong>remove_geometry</strong>(game_object: <code class="docutils literal notranslate"><span class="pre">Object</span></code>) <a class="reference internal" href="#class-wwise-method-remove-geometry"><span class="std std-ref">🔗</span></a></p>
<p>Removes a Geometry Set. Pass the <code class="docutils literal notranslate"><span class="pre">game_object</span></code> that was used to register the geometry to the function.</p>
<p>Calls <code class="docutils literal notranslate"><span class="pre">AK::SpatialAudio::RemoveGeometry</span></code>.</p>
<p>Returns <code class="docutils literal notranslate"><span class="pre">true</span></code> if removing the Geometry Set succeeded.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwise-method-remove-geometry-instance"><code class="docutils literal notranslate"><span class="pre">bool</span></code> <strong>remove_geometry_instance</strong>(geometry_instance: <code class="docutils literal notranslate"><span class="pre">Object</span></code>) <a class="reference internal" href="#class-wwise-method-remove-geometry-instance"><span class="std std-ref">🔗</span></a></p>
<p>Removes a Geometry Instance from the SpatialAudio API.</p>
<p>Calls <code class="docutils literal notranslate"><span class="pre">AK::SpatialAudio::RemoveGeometryInstance</span></code>.</p>
<p>Returns <code class="docutils literal notranslate"><span class="pre">true</span></code> if removing the Geometry Instance succeeded.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwise-method-remove-output"><code class="docutils literal notranslate"><span class="pre">bool</span></code> <strong>remove_output</strong>(output_id: <code class="docutils literal notranslate"><span class="pre">int</span></code>) <a class="reference internal" href="#class-wwise-method-remove-output"><span class="std std-ref">🔗</span></a></p>
<p>Removes an output with the given <code class="docutils literal notranslate"><span class="pre">output_id</span></code>.</p>
<p>Calls <code class="docutils literal notranslate"><span class="pre">AK::SoundEngine::RemoveOutput</span></code>.</p>
<p>Returns <code class="docutils literal notranslate"><span class="pre">true</span></code> if removing the output succeeded.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwise-method-remove-portal"><code class="docutils literal notranslate"><span class="pre">bool</span></code> <strong>remove_portal</strong>(game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>) <a class="reference internal" href="#class-wwise-method-remove-portal"><span class="std std-ref">🔗</span></a></p>
<p>Removes a Portal created previously with <a class="reference internal" href="#class-wwise-method-set-portal"><span class="std std-ref">set_portal</span></a>.</p>
<p>Calls <code class="docutils literal notranslate"><span class="pre">AK::SpatialAudio::RemovePortal</span></code>.</p>
<p>Returns <code class="docutils literal notranslate"><span class="pre">true</span></code> if removing the Portal succeeded.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwise-method-remove-room"><code class="docutils literal notranslate"><span class="pre">bool</span></code> <strong>remove_room</strong>(game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>) <a class="reference internal" href="#class-wwise-method-remove-room"><span class="std std-ref">🔗</span></a></p>
<p>Removes a Room with the given <code class="docutils literal notranslate"><span class="pre">game_object</span></code>.</p>
<p>Calls <code class="docutils literal notranslate"><span class="pre">AK::SpatialAudio::RemoveRoom</span></code>.</p>
<p>Returns <code class="docutils literal notranslate"><span class="pre">true</span></code> if removing the Room succeeded.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwise-method-render-audio"><abbr title="No return value.">void</abbr> <strong>render_audio</strong>() <a class="reference internal" href="#class-wwise-method-render-audio"><span class="std std-ref">🔗</span></a></p>
<p>Processes all commands in the sound engine's command queue. This is called automatically by the WwiseRuntimeManager autoload singleton.</p>
<p>Calls <code class="docutils literal notranslate"><span class="pre">AK::SoundEngine::RenderAudio</span></code>.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwise-method-reset-distance-probe"><code class="docutils literal notranslate"><span class="pre">bool</span></code> <strong>reset_distance_probe</strong>(listener_game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>) <a class="reference internal" href="#class-wwise-method-reset-distance-probe"><span class="std std-ref">🔗</span></a></p>
<p>Clears the Distance Probe for the given <code class="docutils literal notranslate"><span class="pre">listener_game_object</span></code> and reverts to using the listener position for distance calculations.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwise-method-set-2d-position"><code class="docutils literal notranslate"><span class="pre">bool</span></code> <strong>set_2d_position</strong>(game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, transform_2d: <code class="docutils literal notranslate"><span class="pre">Transform2D</span></code>, z_depth: <code class="docutils literal notranslate"><span class="pre">float</span></code>) <a class="reference internal" href="#class-wwise-method-set-2d-position"><span class="std std-ref">🔗</span></a></p>
<p>Sets the 3D position of the given <code class="docutils literal notranslate"><span class="pre">game_object</span></code> with the given <code class="docutils literal notranslate"><span class="pre">transform_2d</span></code> and <code class="docutils literal notranslate"><span class="pre">z_depth</span></code>.</p>
<p>Use the <code class="docutils literal notranslate"><span class="pre">z_depth</span></code> parameter to position the game object on the (virtual) z-axis.</p>
<p>Calls <code class="docutils literal notranslate"><span class="pre">AK::SoundEngine::SetPosition</span></code>.</p>
<p>Returns <code class="docutils literal notranslate"><span class="pre">true</span></code> if setting the position succeeded.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwise-method-set-3d-position"><code class="docutils literal notranslate"><span class="pre">bool</span></code> <strong>set_3d_position</strong>(game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, transform_3d: <code class="docutils literal notranslate"><span class="pre">Transform3D</span></code>) <a class="reference internal" href="#class-wwise-method-set-3d-position"><span class="std std-ref">🔗</span></a></p>
<p>Sets the 3D position of the given <code class="docutils literal notranslate"><span class="pre">game_object</span></code> with the given <code class="docutils literal notranslate"><span class="pre">transform_3d</span></code>.</p>
<p>Calls <code class="docutils literal notranslate"><span class="pre">AK::SoundEngine::SetPosition</span></code>.</p>
<p>Returns <code class="docutils literal notranslate"><span class="pre">true</span></code> if setting the position succeeded.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwise-method-set-banks-path"><abbr title="No return value.">void</abbr> <strong>set_banks_path</strong>(root_output_path: <code class="docutils literal notranslate"><span class="pre">String</span></code>) <a class="reference internal" href="#class-wwise-method-set-banks-path"><span class="std std-ref">🔗</span></a></p>
<p>Configures the root output path for generated SoundBanks.</p>
<p>This can be especially useful when loading SoundBanks from locations outside Godot's virtual filesystem.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwise-method-set-current-language"><abbr title="No return value.">void</abbr> <strong>set_current_language</strong>(language: <code class="docutils literal notranslate"><span class="pre">String</span></code>) <a class="reference internal" href="#class-wwise-method-set-current-language"><span class="std std-ref">🔗</span></a></p>
<p>Sets the current language.</p>
<p>This is performed automatically based on the <code class="docutils literal notranslate"><span class="pre">startup_language</span></code> setting in the Common User Wwise settings (Project Settings).</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwise-method-set-distance-probe"><code class="docutils literal notranslate"><span class="pre">bool</span></code> <strong>set_distance_probe</strong>(listener_game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, probe_game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>) <a class="reference internal" href="#class-wwise-method-set-distance-probe"><span class="std std-ref">🔗</span></a></p>
<p>Sets the given <code class="docutils literal notranslate"><span class="pre">probe_game_object</span></code> to be a Distance Probe for the given <code class="docutils literal notranslate"><span class="pre">listener_game_object</span></code>.</p>
<p>This means attenuation will be calculated from the probe's position, but panning and spatialization will be calculated from the listener.</p>
<p>Returns <code class="docutils literal notranslate"><span class="pre">true</span></code> if the process succeeded.</p>
<p><strong>Note:</strong> Both the Listener and GameObject must be registered before this will succeed.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwise-method-set-early-reflections-aux-send"><code class="docutils literal notranslate"><span class="pre">bool</span></code> <strong>set_early_reflections_aux_send</strong>(game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, aux_id: <code class="docutils literal notranslate"><span class="pre">int</span></code>) <a class="reference internal" href="#class-wwise-method-set-early-reflections-aux-send"><span class="std std-ref">🔗</span></a></p>
<p>Set the given early reflections auxiliary bus <code class="docutils literal notranslate"><span class="pre">aux_id</span></code> for the particular <code class="docutils literal notranslate"><span class="pre">game_object</span></code>.</p>
<p>Calls <code class="docutils literal notranslate"><span class="pre">AK::SpatialAudio::SetEarlyReflectionsAuxSend</span></code>.</p>
<p>Returns <code class="docutils literal notranslate"><span class="pre">true</span></code> if setting the early reflections auxiliary bus succeeded.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwise-method-set-early-reflections-volume"><code class="docutils literal notranslate"><span class="pre">bool</span></code> <strong>set_early_reflections_volume</strong>(game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, volume: <code class="docutils literal notranslate"><span class="pre">float</span></code>) <a class="reference internal" href="#class-wwise-method-set-early-reflections-volume"><span class="std std-ref">🔗</span></a></p>
<p>Set the given early reflections send <code class="docutils literal notranslate"><span class="pre">volume</span></code> for the particular <code class="docutils literal notranslate"><span class="pre">game_object</span></code>.</p>
<p>Calls <code class="docutils literal notranslate"><span class="pre">AK::SpatialAudio::SetEarlyReflectionsVolume</span></code>.</p>
<p>Returns <code class="docutils literal notranslate"><span class="pre">true</span></code> if setting the early reflections send volume succeeded.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwise-method-set-game-object-aux-send-values"><code class="docutils literal notranslate"><span class="pre">bool</span></code> <strong>set_game_object_aux_send_values</strong>(game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, ak_aux_send_values: <code class="docutils literal notranslate"><span class="pre">Array</span></code>, num_send_values: <code class="docutils literal notranslate"><span class="pre">int</span></code>) <a class="reference internal" href="#class-wwise-method-set-game-object-aux-send-values"><span class="std std-ref">🔗</span></a></p>
<p>Sets the Auxiliary Buses to route the specified <code class="docutils literal notranslate"><span class="pre">game_object</span></code>.</p>
<p>Pass an Array of Dictionaries to <code class="docutils literal notranslate"><span class="pre">ak_aux_send_values</span></code> that will represent environments.</p>
<p>The Dictionaries should contain the keys <code class="docutils literal notranslate"><span class="pre">aux_bus_id</span></code> (the Aux Bus ID) and <code class="docutils literal notranslate"><span class="pre">control_value</span></code> (float representing the attenuation or amplification factor applied to the volume of the sound going through the auxiliary bus).</p>
<p>Pass the number of environments to <code class="docutils literal notranslate"><span class="pre">num_send_values</span></code>, 0 to clear the game object's auxiliary send.</p>
<p>Calls <code class="docutils literal notranslate"><span class="pre">AK::SoundEngine::SetGameObjectAuxSendValues</span></code>.</p>
<p>Returns <code class="docutils literal notranslate"><span class="pre">true</span></code> if succeeded.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwise-method-set-game-object-in-room"><code class="docutils literal notranslate"><span class="pre">bool</span></code> <strong>set_game_object_in_room</strong>(game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, room: <code class="docutils literal notranslate"><span class="pre">Node</span></code>) <a class="reference internal" href="#class-wwise-method-set-game-object-in-room"><span class="std std-ref">🔗</span></a></p>
<p>Sets the Room that the GameObject is currently located in.</p>
<p>Pass a previously registered GameObject to <code class="docutils literal notranslate"><span class="pre">game_object</span></code> and the Room to <code class="docutils literal notranslate"><span class="pre">room</span></code>.</p>
<p>Calls <code class="docutils literal notranslate"><span class="pre">AK::SpatialAudio::SetGameObjectInRoom</span></code>.</p>
<p>Returns <code class="docutils literal notranslate"><span class="pre">true</span></code> if succeeded.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwise-method-set-game-object-output-bus-volume"><code class="docutils literal notranslate"><span class="pre">bool</span></code> <strong>set_game_object_output_bus_volume</strong>(game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, listener: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, f_control_value: <code class="docutils literal notranslate"><span class="pre">float</span></code>) <a class="reference internal" href="#class-wwise-method-set-game-object-output-bus-volume"><span class="std std-ref">🔗</span></a></p>
<p>Sets the Output Bus Volume of the given <code class="docutils literal notranslate"><span class="pre">game_object</span></code>.</p>
<p>Calls <code class="docutils literal notranslate"><span class="pre">AK::SoundEngine::SetGameObjectOutputBusVolume</span></code>.</p>
<p>Set <code class="docutils literal notranslate"><span class="pre">listener</span></code> to <code class="docutils literal notranslate"><span class="pre">null</span></code> to set the Output Bus Volume for all connected listeners.</p>
<p>Returns <code class="docutils literal notranslate"><span class="pre">true</span></code> if setting the Output Bus Volume succeeded.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwise-method-set-game-object-radius"><code class="docutils literal notranslate"><span class="pre">bool</span></code> <strong>set_game_object_radius</strong>(game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, outer_radius: <code class="docutils literal notranslate"><span class="pre">float</span></code>, inner_radius: <code class="docutils literal notranslate"><span class="pre">float</span></code>) <a class="reference internal" href="#class-wwise-method-set-game-object-radius"><span class="std std-ref">🔗</span></a></p>
<p>Sets the outer and inner radius for the specified <code class="docutils literal notranslate"><span class="pre">game_object</span></code>.</p>
<p>Calls <code class="docutils literal notranslate"><span class="pre">AK::SpatialAudio::SetGameObjectRadius</span></code>.</p>
<p>Returns <code class="docutils literal notranslate"><span class="pre">true</span></code> if succeeded.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwise-method-set-game-object-to-portal-obstruction"><code class="docutils literal notranslate"><span class="pre">bool</span></code> <strong>set_game_object_to_portal_obstruction</strong>(game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, portal: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, obstruction_value: <code class="docutils literal notranslate"><span class="pre">float</span></code>) <a class="reference internal" href="#class-wwise-method-set-game-object-to-portal-obstruction"><span class="std std-ref">🔗</span></a></p>
<p>Set the obstruction value of the path between a game object and a portal that has been created by Spatial Audio.</p>
<p>Calls <code class="docutils literal notranslate"><span class="pre">SetGameObjectToPortalObstruction</span></code>.</p>
<p>Returns <code class="docutils literal notranslate"><span class="pre">true</span></code> if succeeded.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwise-method-set-geometry"><code class="docutils literal notranslate"><span class="pre">bool</span></code> <strong>set_geometry</strong>(vertices: <code class="docutils literal notranslate"><span class="pre">Array</span></code>, triangles: <code class="docutils literal notranslate"><span class="pre">Array</span></code>, acoustic_texture: <code class="docutils literal notranslate"><span class="pre">WwiseAcousticTexture</span></code>, transission_loss_value: <code class="docutils literal notranslate"><span class="pre">float</span></code>, game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, enable_diffraction: <code class="docutils literal notranslate"><span class="pre">bool</span></code>, enable_diffraction_on_boundary_edges: <code class="docutils literal notranslate"><span class="pre">bool</span></code>) <a class="reference internal" href="#class-wwise-method-set-geometry"><span class="std std-ref">🔗</span></a></p>
<p>Adds a set of geometry from the SpatialAudio module for geometric reflection and diffraction processing on the given <code class="docutils literal notranslate"><span class="pre">game_object</span></code>.</p>
<p><code class="docutils literal notranslate"><span class="pre">vertices</span></code> should be an Array containing Vertices (Vector3).</p>
<p>Pass an Array of triangles (int) to <code class="docutils literal notranslate"><span class="pre">triangles</span></code>.</p>
<p><code class="docutils literal notranslate"><span class="pre">enable_diffraction</span></code> enables or disables geometric diffraction for this geometry.</p>
<p><code class="docutils literal notranslate"><span class="pre">enable_diffraction_on_boundary_edges</span></code> enables or disables geometric diffraction on boundary edges for this geometry.</p>
<p><code class="docutils literal notranslate"><span class="pre">acoustic_texture</span></code> is a WwiseAcousticTexture type. Pass null here if you don't use Acoustic Textures.</p>
<p>Calls <code class="docutils literal notranslate"><span class="pre">AK::SpatialAudio::SetGeometry</span></code>.</p>
<p>Returns <code class="docutils literal notranslate"><span class="pre">true</span></code> if succeeded.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwise-method-set-geometry-instance"><code class="docutils literal notranslate"><span class="pre">bool</span></code> <strong>set_geometry_instance</strong>(associated_geometry: <code class="docutils literal notranslate"><span class="pre">Object</span></code>, transform: <code class="docutils literal notranslate"><span class="pre">Transform3D</span></code>, geometry_instance: <code class="docutils literal notranslate"><span class="pre">Object</span></code>) <a class="reference internal" href="#class-wwise-method-set-geometry-instance"><span class="std std-ref">🔗</span></a></p>
<p>Add or update a geometry instance from the SpatialAudio module for geometric reflection and diffraction processing.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwise-method-set-listeners"><code class="docutils literal notranslate"><span class="pre">bool</span></code> <strong>set_listeners</strong>(emtter: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, listener: <code class="docutils literal notranslate"><span class="pre">Node</span></code>) <a class="reference internal" href="#class-wwise-method-set-listeners"><span class="std std-ref">🔗</span></a></p>
<p>Associates the game object <code class="docutils literal notranslate"><span class="pre">emitter</span></code> with a <code class="docutils literal notranslate"><span class="pre">listener</span></code> object.</p>
<p>Returns <code class="docutils literal notranslate"><span class="pre">true</span></code> if succeeded.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwise-method-set-multiple-positions-2d"><code class="docutils literal notranslate"><span class="pre">bool</span></code> <strong>set_multiple_positions_2d</strong>(game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, positions: <span class="xref std std-ref">Array</span>[<code class="docutils literal notranslate"><span class="pre">Transform2D</span></code>], z_depths: <span class="xref std std-ref">Array</span>[<code class="docutils literal notranslate"><span class="pre">float</span></code>], num_positions: <code class="docutils literal notranslate"><span class="pre">int</span></code>, multi_position_type: AkUtils.MultiPositionType) <a class="reference internal" href="#class-wwise-method-set-multiple-positions-2d"><span class="std std-ref">🔗</span></a></p>
<p>Sets the 3D position of the given <code class="docutils literal notranslate"><span class="pre">game_object</span></code> with the given <code class="docutils literal notranslate"><span class="pre">positions</span></code> array.</p>
<p>Specify the number of position with <code class="docutils literal notranslate"><span class="pre">num_positions</span></code> and the position type with AkUtils.MultiPositionType.</p>
<p>Use the <code class="docutils literal notranslate"><span class="pre">z_depths</span></code> parameter to position the game object on the (virtual) z-axis.</p>
<p>Calls <code class="docutils literal notranslate"><span class="pre">AK::SoundEngine::SetMultiplePositions</span></code>.</p>
<p>Returns <code class="docutils literal notranslate"><span class="pre">true</span></code> if succeeded.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwise-method-set-multiple-positions-3d"><code class="docutils literal notranslate"><span class="pre">bool</span></code> <strong>set_multiple_positions_3d</strong>(game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, positions: <span class="xref std std-ref">Array</span>[<code class="docutils literal notranslate"><span class="pre">Transform3D</span></code>], num_positions: <code class="docutils literal notranslate"><span class="pre">int</span></code>, multi_position_type: AkUtils.MultiPositionType) <a class="reference internal" href="#class-wwise-method-set-multiple-positions-3d"><span class="std std-ref">🔗</span></a></p>
<p>Sets the 3D position of the given <code class="docutils literal notranslate"><span class="pre">game_object</span></code> with the given <code class="docutils literal notranslate"><span class="pre">positions</span></code> array.</p>
<p>Specify the number of position with <code class="docutils literal notranslate"><span class="pre">num_positions</span></code> and the position type with AkUtils.MultiPositionType.</p>
<p>Calls <code class="docutils literal notranslate"><span class="pre">AK::SoundEngine::SetMultiplePositions</span></code>.</p>
<p>Returns <code class="docutils literal notranslate"><span class="pre">true</span></code> if succeeded.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwise-method-set-object-obstruction-and-occlusion"><code class="docutils literal notranslate"><span class="pre">bool</span></code> <strong>set_object_obstruction_and_occlusion</strong>(game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, listener: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, calculated_obs: <code class="docutils literal notranslate"><span class="pre">float</span></code>, calculated_occ: <code class="docutils literal notranslate"><span class="pre">float</span></code>) <a class="reference internal" href="#class-wwise-method-set-object-obstruction-and-occlusion"><span class="std std-ref">🔗</span></a></p>
<p>Sets the obstruction and occlusion levels of the given <code class="docutils literal notranslate"><span class="pre">game_object</span></code>.</p>
<p>The <code class="docutils literal notranslate"><span class="pre">calculated_obs</span></code> and <code class="docutils literal notranslate"><span class="pre">calculated_occ</span></code> values should be calculated by the user of this function.</p>
<p>Calls <code class="docutils literal notranslate"><span class="pre">AK::SoundEngine::SetObjectObstructionAndOcclusion</span></code>.</p>
<p>Returns <code class="docutils literal notranslate"><span class="pre">true</span></code> if succeeded.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwise-method-set-portal"><code class="docutils literal notranslate"><span class="pre">bool</span></code> <strong>set_portal</strong>(game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, transform: <code class="docutils literal notranslate"><span class="pre">Transform3D</span></code>, extent: <code class="docutils literal notranslate"><span class="pre">Vector3</span></code>, front_room: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, back_room: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, enabled: <code class="docutils literal notranslate"><span class="pre">bool</span></code>) <a class="reference internal" href="#class-wwise-method-set-portal"><span class="std std-ref">🔗</span></a></p>
<p>Adds an Acoustic Portal with the given <code class="docutils literal notranslate"><span class="pre">game_object</span></code> at the <code class="docutils literal notranslate"><span class="pre">transform</span></code> position.</p>
<p><code class="docutils literal notranslate"><span class="pre">extent</span></code> defines the dimensions of the portal relative to its center.</p>
<p>Pass room objects created with <a class="reference internal" href="#class-wwise-method-set-room"><span class="std std-ref">set_room</span></a> to <code class="docutils literal notranslate"><span class="pre">front_room</span></code> and <code class="docutils literal notranslate"><span class="pre">back_room</span></code>.</p>
<p><code class="docutils literal notranslate"><span class="pre">enabled</span></code> defines whether the portal is enabled or disabled.</p>
<p><code class="docutils literal notranslate"><span class="pre">Calls</span> <span class="pre">AK::SpatialAudio::SetPortal</span></code>.</p>
<p>Returns <code class="docutils literal notranslate"><span class="pre">true</span></code> if setting the portal succeeded.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwise-method-set-portal-obstruction-and-occlusion"><code class="docutils literal notranslate"><span class="pre">bool</span></code> <strong>set_portal_obstruction_and_occlusion</strong>(portal: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, obstruction_value: <code class="docutils literal notranslate"><span class="pre">float</span></code>, occlusion_value: <code class="docutils literal notranslate"><span class="pre">float</span></code>) <a class="reference internal" href="#class-wwise-method-set-portal-obstruction-and-occlusion"><span class="std std-ref">🔗</span></a></p>
<p>Set the obstruction and occlusion value for a portal that has been registered with Spatial Audio.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwise-method-set-portal-to-portal-obstruction"><code class="docutils literal notranslate"><span class="pre">bool</span></code> <strong>set_portal_to_portal_obstruction</strong>(portal0: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, portal1: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, obstruction_value: <code class="docutils literal notranslate"><span class="pre">float</span></code>) <a class="reference internal" href="#class-wwise-method-set-portal-to-portal-obstruction"><span class="std std-ref">🔗</span></a></p>
<p>Set the obstruction value of the path between two portals that has been created by Spatial Audio.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwise-method-set-random-seed"><abbr title="No return value.">void</abbr> <strong>set_random_seed</strong>(seed: <code class="docutils literal notranslate"><span class="pre">int</span></code>) <a class="reference internal" href="#class-wwise-method-set-random-seed"><span class="std std-ref">🔗</span></a></p>
<p>Sets the random seed value.</p>
<p>Can be used to synchronize randomness across instances of the sound engine.</p>
<p>Calls <code class="docutils literal notranslate"><span class="pre">AK::SoundEngine::SetRandomSeed</span></code>.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwise-method-set-room"><code class="docutils literal notranslate"><span class="pre">bool</span></code> <strong>set_room</strong>(game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, aux_bus_id: <code class="docutils literal notranslate"><span class="pre">int</span></code>, reverb_level: <code class="docutils literal notranslate"><span class="pre">float</span></code>, transmission_loss: <code class="docutils literal notranslate"><span class="pre">float</span></code>, front_vector: <code class="docutils literal notranslate"><span class="pre">Vector3</span></code>, up_vector: <code class="docutils literal notranslate"><span class="pre">Vector3</span></code>, keep_registered: <code class="docutils literal notranslate"><span class="pre">bool</span></code>, associated_geometry: <code class="docutils literal notranslate"><span class="pre">Object</span></code>) <a class="reference internal" href="#class-wwise-method-set-room"><span class="std std-ref">🔗</span></a></p>
<p>Adds a Room with the given <code class="docutils literal notranslate"><span class="pre">game_object</span></code>.</p>
<p>Pass the reverb aux bus that is associated with the room to <code class="docutils literal notranslate"><span class="pre">aux_bus_id</span></code>.</p>
<p>Calls <code class="docutils literal notranslate"><span class="pre">AK::SpatialAudio::SetRoom</span></code>.</p>
<p>Returns <code class="docutils literal notranslate"><span class="pre">true</span></code> if setting the Room succeeded.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwise-method-set-rtpc-value"><code class="docutils literal notranslate"><span class="pre">bool</span></code> <strong>set_rtpc_value</strong>(name: <code class="docutils literal notranslate"><span class="pre">String</span></code>, value: <code class="docutils literal notranslate"><span class="pre">float</span></code>, game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>) <a class="reference internal" href="#class-wwise-method-set-rtpc-value"><span class="std std-ref">🔗</span></a></p>
<p>Sets the RTPC <code class="docutils literal notranslate"><span class="pre">name</span></code> with the given <code class="docutils literal notranslate"><span class="pre">value</span></code> on the <code class="docutils literal notranslate"><span class="pre">game_object</span></code>.</p>
<p>Pass <code class="docutils literal notranslate"><span class="pre">null</span></code> to <code class="docutils literal notranslate"><span class="pre">game_object</span></code> to set a global RTPC value.</p>
<p>Calls <code class="docutils literal notranslate"><span class="pre">AK::SoundEngine::SetRTPCValue</span></code>.</p>
<p>Returns <code class="docutils literal notranslate"><span class="pre">true</span></code> if setting the RTPC succeeded.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwise-method-set-rtpc-value-id"><code class="docutils literal notranslate"><span class="pre">bool</span></code> <strong>set_rtpc_value_id</strong>(id: <code class="docutils literal notranslate"><span class="pre">int</span></code>, value: <code class="docutils literal notranslate"><span class="pre">float</span></code>, game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>) <a class="reference internal" href="#class-wwise-method-set-rtpc-value-id"><span class="std std-ref">🔗</span></a></p>
<p>Sets the RTPC <code class="docutils literal notranslate"><span class="pre">id</span></code> with the given <code class="docutils literal notranslate"><span class="pre">value</span></code> on the <code class="docutils literal notranslate"><span class="pre">game_object</span></code>.</p>
<p>Pass <code class="docutils literal notranslate"><span class="pre">null</span></code> to <code class="docutils literal notranslate"><span class="pre">game_object</span></code> to set a global RTPC value.</p>
<p>Calls <code class="docutils literal notranslate"><span class="pre">AK::SoundEngine::SetRTPCValue</span></code>.</p>
<p>Returns <code class="docutils literal notranslate"><span class="pre">true</span></code> if setting the RTPC succeeded.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwise-method-set-state"><code class="docutils literal notranslate"><span class="pre">bool</span></code> <strong>set_state</strong>(state_group: <code class="docutils literal notranslate"><span class="pre">String</span></code>, state_value: <code class="docutils literal notranslate"><span class="pre">String</span></code>) <a class="reference internal" href="#class-wwise-method-set-state"><span class="std std-ref">🔗</span></a></p>
<p>Sets the given <code class="docutils literal notranslate"><span class="pre">state_value</span></code> of the <code class="docutils literal notranslate"><span class="pre">state_group</span></code>.</p>
<p>Calls <code class="docutils literal notranslate"><span class="pre">AK::SoundEngine::SetState</span></code>.</p>
<p>Returns <code class="docutils literal notranslate"><span class="pre">true</span></code> if setting the State succeeded.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwise-method-set-state-id"><code class="docutils literal notranslate"><span class="pre">bool</span></code> <strong>set_state_id</strong>(state_group_id: <code class="docutils literal notranslate"><span class="pre">int</span></code>, state_value_id: <code class="docutils literal notranslate"><span class="pre">int</span></code>) <a class="reference internal" href="#class-wwise-method-set-state-id"><span class="std std-ref">🔗</span></a></p>
<p>Sets the given <code class="docutils literal notranslate"><span class="pre">state_value_id</span></code> of the <code class="docutils literal notranslate"><span class="pre">state_group_id</span></code>.</p>
<p>Calls <code class="docutils literal notranslate"><span class="pre">AK::SoundEngine::SetState</span></code>.</p>
<p>Returns <code class="docutils literal notranslate"><span class="pre">true</span></code> if setting the State succeeded.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwise-method-set-switch"><code class="docutils literal notranslate"><span class="pre">bool</span></code> <strong>set_switch</strong>(switch_group: <code class="docutils literal notranslate"><span class="pre">String</span></code>, switch_value: <code class="docutils literal notranslate"><span class="pre">String</span></code>, game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>) <a class="reference internal" href="#class-wwise-method-set-switch"><span class="std std-ref">🔗</span></a></p>
<p>Sets the given <code class="docutils literal notranslate"><span class="pre">switch_value</span></code> of the <code class="docutils literal notranslate"><span class="pre">switch_group</span></code> on the given <code class="docutils literal notranslate"><span class="pre">game_object</span></code>.</p>
<p>Calls <code class="docutils literal notranslate"><span class="pre">AK::SoundEngine::SetSwitch</span></code>.</p>
<p>Returns <code class="docutils literal notranslate"><span class="pre">true</span></code> if setting the Switch succeeded.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwise-method-set-switch-id"><code class="docutils literal notranslate"><span class="pre">bool</span></code> <strong>set_switch_id</strong>(switch_group_id: <code class="docutils literal notranslate"><span class="pre">int</span></code>, switch_value_id: <code class="docutils literal notranslate"><span class="pre">int</span></code>, game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>) <a class="reference internal" href="#class-wwise-method-set-switch-id"><span class="std std-ref">🔗</span></a></p>
<p>Sets the given <code class="docutils literal notranslate"><span class="pre">switch_value_id</span></code> of the <code class="docutils literal notranslate"><span class="pre">switch_group_id</span></code> on the given <code class="docutils literal notranslate"><span class="pre">game_object</span></code>.</p>
<p>Calls <code class="docutils literal notranslate"><span class="pre">AK::SoundEngine::SetSwitch</span></code>.</p>
<p>Returns <code class="docutils literal notranslate"><span class="pre">true</span></code> if setting the Switch succeeded.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwise-method-shutdown"><abbr title="No return value.">void</abbr> <strong>shutdown</strong>() <a class="reference internal" href="#class-wwise-method-shutdown"><span class="std std-ref">🔗</span></a></p>
<p>Shuts down the Wwise sound engine. This is called automatically by the WwiseRuntimeManager autoload singleton.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwise-method-stop-all"><abbr title="No return value.">void</abbr> <strong>stop_all</strong>(game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code> = null) <a class="reference internal" href="#class-wwise-method-stop-all"><span class="std std-ref">🔗</span></a></p>
<p>Stops the current content playing associated to the specified <code class="docutils literal notranslate"><span class="pre">game_object</span></code>.</p>
<p>If no game object is specified, all sounds will be stopped.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwise-method-stop-event"><abbr title="No return value.">void</abbr> <strong>stop_event</strong>(playing_id: <code class="docutils literal notranslate"><span class="pre">int</span></code>, fade_time: <code class="docutils literal notranslate"><span class="pre">int</span></code>, interpolation: AkUtils.AkCurveInterpolation) <a class="reference internal" href="#class-wwise-method-stop-event"><span class="std std-ref">🔗</span></a></p>
<p>Stops an Event with the given <code class="docutils literal notranslate"><span class="pre">playing_id</span></code>.</p>
<p><code class="docutils literal notranslate"><span class="pre">fade_time</span></code> describes the fade time duration in milliseconds.</p>
<p>Pass the AkUtils.AkCurveInterpolation value to <code class="docutils literal notranslate"><span class="pre">interpolation</span></code>.</p>
<p>Calls <code class="docutils literal notranslate"><span class="pre">AK::SoundEngine::ExecuteActionOnPlayingID</span></code>.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwise-method-stop-midi-on-event-id"><code class="docutils literal notranslate"><span class="pre">bool</span></code> <strong>stop_midi_on_event_id</strong>(event_id: <code class="docutils literal notranslate"><span class="pre">int</span></code>, game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>) <a class="reference internal" href="#class-wwise-method-stop-midi-on-event-id"><span class="std std-ref">🔗</span></a></p>
<p>Stops MIDI notes on all nodes that are referenced in the specified event in an action of type play, with the specified <code class="docutils literal notranslate"><span class="pre">game_object</span></code>.</p>
<p>Calls <code class="docutils literal notranslate"><span class="pre">AK::SoundEngine::StopMIDIOnEvent</span></code>.</p>
<p>Returns <code class="docutils literal notranslate"><span class="pre">true</span></code> if succeeded.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwise-method-suspend"><code class="docutils literal notranslate"><span class="pre">bool</span></code> <strong>suspend</strong>(render_anyway: <code class="docutils literal notranslate"><span class="pre">bool</span></code>) <a class="reference internal" href="#class-wwise-method-suspend"><span class="std std-ref">🔗</span></a></p>
<p>Suspends the sound engine.</p>
<p>Set <code class="docutils literal notranslate"><span class="pre">render_anyway</span></code> to true if your game still runs in backround.</p>
<p>Calls <code class="docutils literal notranslate"><span class="pre">AK::SoundEngine::Suspend</span></code>.</p>
<p>Returns <code class="docutils literal notranslate"><span class="pre">true</span></code> if suspending the sound engine succeeded.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwise-method-unload-bank"><code class="docutils literal notranslate"><span class="pre">bool</span></code> <strong>unload_bank</strong>(bank_name: <code class="docutils literal notranslate"><span class="pre">String</span></code>) <a class="reference internal" href="#class-wwise-method-unload-bank"><span class="std std-ref">🔗</span></a></p>
<p>Unloads a SoundBank with the given <code class="docutils literal notranslate"><span class="pre">bank_name</span></code> synchronously.</p>
<p>Calls <code class="docutils literal notranslate"><span class="pre">AK::SoundEngine::UnloadBank</span></code>.</p>
<p>Returns <code class="docutils literal notranslate"><span class="pre">true</span></code> if SoundBank unloading succeeded.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwise-method-unload-bank-async"><code class="docutils literal notranslate"><span class="pre">bool</span></code> <strong>unload_bank_async</strong>(bank_name: <code class="docutils literal notranslate"><span class="pre">String</span></code>, cookie: <code class="docutils literal notranslate"><span class="pre">Callable</span></code>) <a class="reference internal" href="#class-wwise-method-unload-bank-async"><span class="std std-ref">🔗</span></a></p>
<p>Unloads a SoundBank with the given <code class="docutils literal notranslate"><span class="pre">bank_name</span></code> asynchronously.</p>
<p>Calls <code class="docutils literal notranslate"><span class="pre">AK::SoundEngine::UnloadBank</span></code>.</p>
<p>Returns <code class="docutils literal notranslate"><span class="pre">true</span></code> if the SoundBank unloading request succeeded.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwise-method-unload-bank-async-id"><code class="docutils literal notranslate"><span class="pre">bool</span></code> <strong>unload_bank_async_id</strong>(bank_id: <code class="docutils literal notranslate"><span class="pre">int</span></code>, cookie: <code class="docutils literal notranslate"><span class="pre">Callable</span></code>) <a class="reference internal" href="#class-wwise-method-unload-bank-async-id"><span class="std std-ref">🔗</span></a></p>
<p>Unloads a SoundBank with the given <code class="docutils literal notranslate"><span class="pre">bank_id</span></code> asynchronously.</p>
<p>Calls <code class="docutils literal notranslate"><span class="pre">AK::SoundEngine::UnloadBank</span></code>.</p>
<p>Returns <code class="docutils literal notranslate"><span class="pre">true</span></code> if the SoundBank unloading request succeeded.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwise-method-unload-bank-id"><code class="docutils literal notranslate"><span class="pre">bool</span></code> <strong>unload_bank_id</strong>(bank_id: <code class="docutils literal notranslate"><span class="pre">int</span></code>) <a class="reference internal" href="#class-wwise-method-unload-bank-id"><span class="std std-ref">🔗</span></a></p>
<p>Unloads a SoundBank with the given <code class="docutils literal notranslate"><span class="pre">bank_id</span></code> synchronously.</p>
<p>Calls <code class="docutils literal notranslate"><span class="pre">AK::SoundEngine::UnloadBank</span></code>.</p>
<p>Returns <code class="docutils literal notranslate"><span class="pre">true</span></code> if SoundBank unloading succeeded.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwise-method-unregister-game-obj"><code class="docutils literal notranslate"><span class="pre">bool</span></code> <strong>unregister_game_obj</strong>(game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>) <a class="reference internal" href="#class-wwise-method-unregister-game-obj"><span class="std std-ref">🔗</span></a></p>
<p>Unregisters the given <code class="docutils literal notranslate"><span class="pre">game_object</span></code>.</p>
<p>Calls <code class="docutils literal notranslate"><span class="pre">AK::SoundEngine::UnregisterGameObj</span></code>.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwise-method-wakeup-from-suspend"><code class="docutils literal notranslate"><span class="pre">bool</span></code> <strong>wakeup_from_suspend</strong>() <a class="reference internal" href="#class-wwise-method-wakeup-from-suspend"><span class="std std-ref">🔗</span></a></p>
<p>Wakes up the sound engine and starts processing audio again.</p>
<p>Calls <code class="docutils literal notranslate"><span class="pre">AK::SoundEngine::WakeupFromSuspend</span></code>.</p>
<p>Returns <code class="docutils literal notranslate"><span class="pre">true</span></code> if waking up the sound engine succeeded.</p>
</section>
</section>
<span id="document-class_wwisebank"></span><section id="wwisebank">
<span id="class-wwisebank"></span><h2>WwiseBank<a class="headerlink" href="#wwisebank" title="Link to this heading">¶</a></h2>
<p><strong>Inherits:</strong></p>
<p>This type can be used to load/unload SoundBanks.</p>
<section class="classref-reftable-group" id="methods">
<h3>Methods<a class="headerlink" href="#methods" title="Link to this heading">¶</a></h3>
<table class="docutils align-default">
<tbody>
<tr class="row-odd"><td><p><abbr title="No return value.">void</abbr></p></td>
<td><p><a class="reference internal" href="#class-wwisebank-method-load"><span class="std std-ref">load</span></a>()</p></td>
</tr>
<tr class="row-even"><td><p><abbr title="No return value.">void</abbr></p></td>
<td><p><a class="reference internal" href="#class-wwisebank-method-unload"><span class="std std-ref">unload</span></a>()</p></td>
</tr>
</tbody>
</table>
</section>
<hr class="classref-section-separator docutils" />
<section class="classref-descriptions-group" id="method-descriptions">
<h3>Method Descriptions<a class="headerlink" href="#method-descriptions" title="Link to this heading">¶</a></h3>
<p class="classref-method" id="class-wwisebank-method-load"><abbr title="No return value.">void</abbr> <strong>load</strong>() <a class="reference internal" href="#class-wwisebank-method-load"><span class="std std-ref">🔗</span></a></p>
<p>Loads this SoundBank.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwisebank-method-unload"><abbr title="No return value.">void</abbr> <strong>unload</strong>() <a class="reference internal" href="#class-wwisebank-method-unload"><span class="std std-ref">🔗</span></a></p>
<p>Unloads this SoundBank.</p>
</section>
</section>
<span id="document-class_wwiseevent"></span><section id="wwiseevent">
<span id="class-wwiseevent"></span><h2>WwiseEvent<a class="headerlink" href="#wwiseevent" title="Link to this heading">¶</a></h2>
<p><strong>Inherits:</strong></p>
<section class="classref-introduction-group" id="description">
<h3>Description<a class="headerlink" href="#description" title="Link to this heading">¶</a></h3>
<p>This type can be used to post Events to the sound engine.</p>
</section>
<section class="classref-reftable-group" id="properties">
<h3>Properties<a class="headerlink" href="#properties" title="Link to this heading">¶</a></h3>
<table class="docutils align-default">
<tbody>
<tr class="row-odd"><td><p><code class="docutils literal notranslate"><span class="pre">int</span></code></p></td>
<td><p><a class="reference internal" href="#class-wwiseevent-property-bank-id"><span class="std std-ref">bank_id</span></a></p></td>
<td><p><code class="docutils literal notranslate"><span class="pre">0</span></code></p></td>
</tr>
<tr class="row-even"><td><p><code class="docutils literal notranslate"><span class="pre">bool</span></code></p></td>
<td><p><a class="reference internal" href="#class-wwiseevent-property-is-auto-bank-loaded"><span class="std std-ref">is_auto_bank_loaded</span></a></p></td>
<td><p><code class="docutils literal notranslate"><span class="pre">false</span></code></p></td>
</tr>
<tr class="row-odd"><td><p><code class="docutils literal notranslate"><span class="pre">bool</span></code></p></td>
<td><p><a class="reference internal" href="#class-wwiseevent-property-is-in-user-defined-sound-bank"><span class="std std-ref">is_in_user_defined_sound_bank</span></a></p></td>
<td><p><code class="docutils literal notranslate"><span class="pre">false</span></code></p></td>
</tr>
</tbody>
</table>
</section>
<section class="classref-reftable-group" id="methods">
<h3>Methods<a class="headerlink" href="#methods" title="Link to this heading">¶</a></h3>
<table class="docutils align-default">
<tbody>
<tr class="row-odd"><td><p><abbr title="No return value.">void</abbr></p></td>
<td><p><a class="reference internal" href="#class-wwiseevent-method-execute-action"><span class="std std-ref">execute_action</span></a>(game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, action_on_event_type: AkUtils.AkActionOnEventType, transition_duration: <code class="docutils literal notranslate"><span class="pre">int</span></code>, fade_curve: AkUtils.AkCurveInterpolation)</p></td>
</tr>
<tr class="row-even"><td><p><code class="docutils literal notranslate"><span class="pre">int</span></code></p></td>
<td><p><a class="reference internal" href="#class-wwiseevent-method-post"><span class="std std-ref">post</span></a>(game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>)</p></td>
</tr>
<tr class="row-odd"><td><p><code class="docutils literal notranslate"><span class="pre">int</span></code></p></td>
<td><p><a class="reference internal" href="#class-wwiseevent-method-post-callback"><span class="std std-ref">post_callback</span></a>(game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, flags: AkUtils.AkCallbackType, cookie: <code class="docutils literal notranslate"><span class="pre">Callable</span></code>)</p></td>
</tr>
<tr class="row-even"><td><p><abbr title="No return value.">void</abbr></p></td>
<td><p><a class="reference internal" href="#class-wwiseevent-method-post-midi"><span class="std std-ref">post_midi</span></a>(game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, midi_posts: <span class="xref std std-ref">Array</span>[<code class="docutils literal notranslate"><span class="pre">AkMidiPost</span></code>])</p></td>
</tr>
<tr class="row-odd"><td><p><abbr title="No return value.">void</abbr></p></td>
<td><p><a class="reference internal" href="#class-wwiseevent-method-stop"><span class="std std-ref">stop</span></a>(game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, transition_duration: <code class="docutils literal notranslate"><span class="pre">int</span></code> = 0, fade_curve: AkUtils.AkCurveInterpolation = 4)</p></td>
</tr>
<tr class="row-even"><td><p><abbr title="No return value.">void</abbr></p></td>
<td><p><a class="reference internal" href="#class-wwiseevent-method-stop-midi"><span class="std std-ref">stop_midi</span></a>(game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>)</p></td>
</tr>
</tbody>
</table>
</section>
<hr class="classref-section-separator docutils" />
<section class="classref-descriptions-group" id="property-descriptions">
<h3>Property Descriptions<a class="headerlink" href="#property-descriptions" title="Link to this heading">¶</a></h3>
<p class="classref-property" id="class-wwiseevent-property-bank-id"><code class="docutils literal notranslate"><span class="pre">int</span></code> <strong>bank_id</strong> = <code class="docutils literal notranslate"><span class="pre">0</span></code> <a class="reference internal" href="#class-wwiseevent-property-bank-id"><span class="std std-ref">🔗</span></a></p>
<ul class="classref-property-setget simple">
<li><p><abbr title="No return value.">void</abbr> <strong>set_bank_id</strong>(value: <code class="docutils literal notranslate"><span class="pre">int</span></code>)</p></li>
<li><p><code class="docutils literal notranslate"><span class="pre">int</span></code> <strong>get_bank_id</strong>()</p></li>
</ul>
<div class="contribute docutils container">
<p>There is currently no description for this property. Please help us by <span class="xref std std-ref">contributing one</span>!</p>
</div>
<hr class="classref-item-separator docutils" />
<p class="classref-property" id="class-wwiseevent-property-is-auto-bank-loaded"><code class="docutils literal notranslate"><span class="pre">bool</span></code> <strong>is_auto_bank_loaded</strong> = <code class="docutils literal notranslate"><span class="pre">false</span></code> <a class="reference internal" href="#class-wwiseevent-property-is-auto-bank-loaded"><span class="std std-ref">🔗</span></a></p>
<ul class="classref-property-setget simple">
<li><p><abbr title="No return value.">void</abbr> <strong>set_is_auto_bank_loaded</strong>(value: <code class="docutils literal notranslate"><span class="pre">bool</span></code>)</p></li>
<li><p><code class="docutils literal notranslate"><span class="pre">bool</span></code> <strong>get_is_auto_bank_loaded</strong>()</p></li>
</ul>
<div class="contribute docutils container">
<p>There is currently no description for this property. Please help us by <span class="xref std std-ref">contributing one</span>!</p>
</div>
<hr class="classref-item-separator docutils" />
<p class="classref-property" id="class-wwiseevent-property-is-in-user-defined-sound-bank"><code class="docutils literal notranslate"><span class="pre">bool</span></code> <strong>is_in_user_defined_sound_bank</strong> = <code class="docutils literal notranslate"><span class="pre">false</span></code> <a class="reference internal" href="#class-wwiseevent-property-is-in-user-defined-sound-bank"><span class="std std-ref">🔗</span></a></p>
<ul class="classref-property-setget simple">
<li><p><abbr title="No return value.">void</abbr> <strong>set_is_in_user_defined_sound_bank</strong>(value: <code class="docutils literal notranslate"><span class="pre">bool</span></code>)</p></li>
<li><p><code class="docutils literal notranslate"><span class="pre">bool</span></code> <strong>get_is_in_user_defined_sound_bank</strong>()</p></li>
</ul>
<div class="contribute docutils container">
<p>There is currently no description for this property. Please help us by <span class="xref std std-ref">contributing one</span>!</p>
</div>
</section>
<hr class="classref-section-separator docutils" />
<section class="classref-descriptions-group" id="method-descriptions">
<h3>Method Descriptions<a class="headerlink" href="#method-descriptions" title="Link to this heading">¶</a></h3>
<p class="classref-method" id="class-wwiseevent-method-execute-action"><abbr title="No return value.">void</abbr> <strong>execute_action</strong>(game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, action_on_event_type: AkUtils.AkActionOnEventType, transition_duration: <code class="docutils literal notranslate"><span class="pre">int</span></code>, fade_curve: AkUtils.AkCurveInterpolation) <a class="reference internal" href="#class-wwiseevent-method-execute-action"><span class="std std-ref">🔗</span></a></p>
<p>Executes various actions on this Event associated with a GameObject.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwiseevent-method-post"><code class="docutils literal notranslate"><span class="pre">int</span></code> <strong>post</strong>(game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>) <a class="reference internal" href="#class-wwiseevent-method-post"><span class="std std-ref">🔗</span></a></p>
<p>Posts this Event on a GameObject.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwiseevent-method-post-callback"><code class="docutils literal notranslate"><span class="pre">int</span></code> <strong>post_callback</strong>(game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, flags: AkUtils.AkCallbackType, cookie: <code class="docutils literal notranslate"><span class="pre">Callable</span></code>) <a class="reference internal" href="#class-wwiseevent-method-post-callback"><span class="std std-ref">🔗</span></a></p>
<p>Posts this Event on a GameObject (with callback).</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwiseevent-method-post-midi"><abbr title="No return value.">void</abbr> <strong>post_midi</strong>(game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, midi_posts: <span class="xref std std-ref">Array</span>[<code class="docutils literal notranslate"><span class="pre">AkMidiPost</span></code>]) <a class="reference internal" href="#class-wwiseevent-method-post-midi"><span class="std std-ref">🔗</span></a></p>
<p>Posts MIDI Events on this Event associated with a GameObject.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwiseevent-method-stop"><abbr title="No return value.">void</abbr> <strong>stop</strong>(game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, transition_duration: <code class="docutils literal notranslate"><span class="pre">int</span></code> = 0, fade_curve: AkUtils.AkCurveInterpolation = 4) <a class="reference internal" href="#class-wwiseevent-method-stop"><span class="std std-ref">🔗</span></a></p>
<p>Stops this Event associated with a GameObject</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwiseevent-method-stop-midi"><abbr title="No return value.">void</abbr> <strong>stop_midi</strong>(game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>) <a class="reference internal" href="#class-wwiseevent-method-stop-midi"><span class="std std-ref">🔗</span></a></p>
<p>Stops MIDI Events on this Event associated with a GameObject.</p>
</section>
</section>
<span id="document-class_wwisertpc"></span><section id="wwisertpc">
<span id="class-wwisertpc"></span><h2>WwiseRTPC<a class="headerlink" href="#wwisertpc" title="Link to this heading">¶</a></h2>
<p><strong>Inherits:</strong></p>
<p>This type can be used to set game parameter values to the sound engine.</p>
<section class="classref-reftable-group" id="methods">
<h3>Methods<a class="headerlink" href="#methods" title="Link to this heading">¶</a></h3>
<table class="docutils align-default">
<tbody>
<tr class="row-odd"><td><p><code class="docutils literal notranslate"><span class="pre">float</span></code></p></td>
<td><p><a class="reference internal" href="#class-wwisertpc-method-get-global-value"><span class="std std-ref">get_global_value</span></a>()</p></td>
</tr>
<tr class="row-even"><td><p><code class="docutils literal notranslate"><span class="pre">float</span></code></p></td>
<td><p><a class="reference internal" href="#class-wwisertpc-method-get-value"><span class="std std-ref">get_value</span></a>(game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>)</p></td>
</tr>
<tr class="row-odd"><td><p><abbr title="No return value.">void</abbr></p></td>
<td><p><a class="reference internal" href="#class-wwisertpc-method-set-global-value"><span class="std std-ref">set_global_value</span></a>(value: <code class="docutils literal notranslate"><span class="pre">float</span></code>)</p></td>
</tr>
<tr class="row-even"><td><p><abbr title="No return value.">void</abbr></p></td>
<td><p><a class="reference internal" href="#class-wwisertpc-method-set-value"><span class="std std-ref">set_value</span></a>(game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, value: <code class="docutils literal notranslate"><span class="pre">float</span></code>)</p></td>
</tr>
</tbody>
</table>
</section>
<hr class="classref-section-separator docutils" />
<section class="classref-descriptions-group" id="method-descriptions">
<h3>Method Descriptions<a class="headerlink" href="#method-descriptions" title="Link to this heading">¶</a></h3>
<p class="classref-method" id="class-wwisertpc-method-get-global-value"><code class="docutils literal notranslate"><span class="pre">float</span></code> <strong>get_global_value</strong>() <a class="reference internal" href="#class-wwisertpc-method-get-global-value"><span class="std std-ref">🔗</span></a></p>
<p>Gets the global value for this RTPC.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwisertpc-method-get-value"><code class="docutils literal notranslate"><span class="pre">float</span></code> <strong>get_value</strong>(game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>) <a class="reference internal" href="#class-wwisertpc-method-get-value"><span class="std std-ref">🔗</span></a></p>
<p>Gets the value associated with the <code class="docutils literal notranslate"><span class="pre">game_object</span></code> for this RTPC.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwisertpc-method-set-global-value"><abbr title="No return value.">void</abbr> <strong>set_global_value</strong>(value: <code class="docutils literal notranslate"><span class="pre">float</span></code>) <a class="reference internal" href="#class-wwisertpc-method-set-global-value"><span class="std std-ref">🔗</span></a></p>
<p>Set the global value for this RTPC.</p>
<hr class="classref-item-separator docutils" />
<p class="classref-method" id="class-wwisertpc-method-set-value"><abbr title="No return value.">void</abbr> <strong>set_value</strong>(game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>, value: <code class="docutils literal notranslate"><span class="pre">float</span></code>) <a class="reference internal" href="#class-wwisertpc-method-set-value"><span class="std std-ref">🔗</span></a></p>
<p>Sets the value associated with the <code class="docutils literal notranslate"><span class="pre">game_object</span></code> for this RTPC.</p>
</section>
</section>
<span id="document-class_wwisestate"></span><section id="wwisestate">
<span id="class-wwisestate"></span><h2>WwiseState<a class="headerlink" href="#wwisestate" title="Link to this heading">¶</a></h2>
<p><strong>Inherits:</strong></p>
<p>This type can be used to set Wwise States.</p>
<section class="classref-reftable-group" id="methods">
<h3>Methods<a class="headerlink" href="#methods" title="Link to this heading">¶</a></h3>
<table class="docutils align-default">
<tbody>
<tr class="row-odd"><td><p><abbr title="No return value.">void</abbr></p></td>
<td><p><a class="reference internal" href="#class-wwisestate-method-set-value"><span class="std std-ref">set_value</span></a>()</p></td>
</tr>
</tbody>
</table>
</section>
<hr class="classref-section-separator docutils" />
<section class="classref-descriptions-group" id="method-descriptions">
<h3>Method Descriptions<a class="headerlink" href="#method-descriptions" title="Link to this heading">¶</a></h3>
<p class="classref-method" id="class-wwisestate-method-set-value"><abbr title="No return value.">void</abbr> <strong>set_value</strong>() <a class="reference internal" href="#class-wwisestate-method-set-value"><span class="std std-ref">🔗</span></a></p>
<p>Sets this State value.</p>
</section>
</section>
<span id="document-class_wwiseswitch"></span><section id="wwiseswitch">
<span id="class-wwiseswitch"></span><h2>WwiseSwitch<a class="headerlink" href="#wwiseswitch" title="Link to this heading">¶</a></h2>
<p><strong>Inherits:</strong></p>
<p>This type can be used to set Switch values on game objects.</p>
<section class="classref-reftable-group" id="methods">
<h3>Methods<a class="headerlink" href="#methods" title="Link to this heading">¶</a></h3>
<table class="docutils align-default">
<tbody>
<tr class="row-odd"><td><p><abbr title="No return value.">void</abbr></p></td>
<td><p><a class="reference internal" href="#class-wwiseswitch-method-set-value"><span class="std std-ref">set_value</span></a>(game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>)</p></td>
</tr>
</tbody>
</table>
</section>
<hr class="classref-section-separator docutils" />
<section class="classref-descriptions-group" id="method-descriptions">
<h3>Method Descriptions<a class="headerlink" href="#method-descriptions" title="Link to this heading">¶</a></h3>
<p class="classref-method" id="class-wwiseswitch-method-set-value"><abbr title="No return value.">void</abbr> <strong>set_value</strong>(game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>) <a class="reference internal" href="#class-wwiseswitch-method-set-value"><span class="std std-ref">🔗</span></a></p>
<p>Sets this Switch value for the associated <code class="docutils literal notranslate"><span class="pre">game_object</span></code></p>
</section>
</section>
<span id="document-class_wwisetrigger"></span><section id="wwisetrigger">
<span id="class-wwisetrigger"></span><h2>WwiseTrigger<a class="headerlink" href="#wwisetrigger" title="Link to this heading">¶</a></h2>
<p><strong>Inherits:</strong></p>
<p>This type can be used to post triggers to the sound engine.</p>
<section class="classref-reftable-group" id="methods">
<h3>Methods<a class="headerlink" href="#methods" title="Link to this heading">¶</a></h3>
<table class="docutils align-default">
<tbody>
<tr class="row-odd"><td><p><abbr title="No return value.">void</abbr></p></td>
<td><p><a class="reference internal" href="#class-wwisetrigger-method-post"><span class="std std-ref">post</span></a>(game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>)</p></td>
</tr>
</tbody>
</table>
</section>
<hr class="classref-section-separator docutils" />
<section class="classref-descriptions-group" id="method-descriptions">
<h3>Method Descriptions<a class="headerlink" href="#method-descriptions" title="Link to this heading">¶</a></h3>
<p class="classref-method" id="class-wwisetrigger-method-post"><abbr title="No return value.">void</abbr> <strong>post</strong>(game_object: <code class="docutils literal notranslate"><span class="pre">Node</span></code>) <a class="reference internal" href="#class-wwisetrigger-method-post"><span class="std std-ref">🔗</span></a></p>
<p>Posts this Trigger for the associated <code class="docutils literal notranslate"><span class="pre">game_object</span></code>.</p>
