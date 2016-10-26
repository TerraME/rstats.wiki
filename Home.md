<h3>Prerequisites:</h3>
<ul>
  <li>Lua 5.3</li>
  <li>TerraME >= 2.0.0 Beta 3</li>
  <li><a href = "http://w3.impa.br/~diego/software/luasocket/">Lua socket</a></li>
  <li><a href = "https://github.com/ToxicFrog/vstruct">Lua vstruct</a></li>
</ul>

<h3>Instructions Ubuntu:</h3>
<ol>
  <li>Start a terminal. Press <code>Ctr + Alt + T</code></li>
	<li>Install R. (<a href = "https://cran.r-project.org/bin/linux/ubuntu/README.html">instructions</a>)</li>
  <li>Install Rserve:</li>
  <ol>
    <li>Start R (by terminal).</li> 
	<li><code>sudo R</code></li>
    <li>Install Rserve.</li> 
	<li><code>install.packages("Rserve")</code></li>
    <li>Exit R.</li> 
	<li><code>quit()</code></li>
  </ol>

  <li>Install Lua.</li>
  <ol>
    <li><code>sudo apt-get install lua5.3 liblua5.3-dev</code></li>
  </ol>

  <li>Install luasocket:</li>
  <ol>
    <li><code>git clone https://github.com/phcosta29/luasocket-lua5.3.git</code></li>
    <li><code>cd luasocket</code></li>
    <li><code>make</code></li>
    <li><code>sudo make install</code></li>
    <li><code>lua test/hello.lua</code></li>
    <li><code>cd ..</code></li>
    <li><b>NOTE</b>: If luasocket compilation fails because of missing headers (e.g. lua.h),copy them to the common header folder. For example:
      <ol>
      <li><code>sudo ln -s /usr/include/lua5.3/lua.h /usr/include/lua.h</code></li>
      <li><code>sudo ln -s /usr/include/lua5.3/luaconf.h /usr/include/luaconf.h</code></li>
      <li><code>sudo ln -s /usr/include/lua5.3/lauxlib.h /usr/include/lauxlib.h</code></li>
    </ol>
    </li>
  </ol>

  <li>Install vstruct:</li>
  <ol>
    <li><code>git clone https://github.com/ToxicFrog/vstruct.git</code></li>
    <li><code>sudo cp -r vstruct /usr/local/share/lua/5.3/</code></li>
    <li><code>lua vstruct/test.lua</code></li>
  </ol>

   <li>Start Rserve. On a dfferent terminal type <code>R CMD Rserve</code>. Or done:</li> 
   <ol>	
	<li><code>R</code></li>
	<li><code>library(Rserve)</code></li>
	<li><code>Rserve(debug=TRUE)</code>.</li>
   </ol>
    	<li>And have a good time!</li>
  </ol>