<body>
    <h1>Trampoline</h1>
    <div class="highlight highlight-source-python">
        <pre>import</pre>
    <div>
    <p>⚠️ Not thread safe as it uses a class variable to detemine stacking status</p>
    <p>* as in : if the current call was from another instance of <code>Trampoline</code></p>
    <p>"Bounces" calls off the call stack</p>
    <table>
        <caption>Sample Usage(s)</caption>
        <tr>
            <td></td>
            <th scope="col">Without</th>
            <th scope="col">With</th>
        </tr>
        <tr>
            <th scope="row">Recursive Function</th>
            <td><img src=".\Trampoline\Function.Without.png"></td>
            <td><img src=".\Trampoline\Function.With.png"></td>
        </tr>
        <tr>
            <th scope="row">Recursive Method</th>
            <td><img src=".\Trampoline\Method.Without.png"></td>
            <td><img src=".\Trampoline\Method.With.png"></td>
        </tr>
        <tr>
            <th scope="row">Mixed Chain<br>
                <span>* Notice that the <code>@Trampoline</code> decorator has unstacked calls between <code>functionA</code> and <code>Class.MethodC</code></span>
            </th>
            <td><img src=".\Trampoline\Chain.Without.png"></td>
            <td><img src=".\Trampoline\Chain.With.png"></td>
        </tr>
    </table>
</body>
