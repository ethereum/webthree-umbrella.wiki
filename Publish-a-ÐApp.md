The latest TurboEthereum bundle (webthree-umbrella) now supports the loading of published DApps. This is a quick tutorial on how to publish your DApp.

Let's assume you have a super-simple two file DApp composed of `dapp.html` and `dapp.sol`:

```
//dapp.sol

contract Counter
{
event NewBest(bytes32 what);
function like(bytes32 what) { if (++count[what] > count[best]) { best = what; NewBest(what); } }
mapping ( bytes32 => int ) public count;
bytes32 public best;
}
```

```
<!--dapp.html-->
<html>
<head>
<script>
var web3;
var Counter = web3.eth.contract([{"constant":true,"inputs":[{"name":"","type":"bytes32"}],"name":"count","outputs":[{"name":"","type":"int256"}],"type":"function"},{"constant":false,"inputs":[{"name":"what","type":"bytes32"}],"name":"like","outputs":[],"type":"function"},{"constant":true,"inputs":[],"name":"best","outputs":[{"name":"","type":"bytes32"}],"type":"function"},{"anonymous":false,"inputs":[{"indexed":false,"name":"what","type":"bytes32"}],"name":"NewBest","type":"event"}]);
var theCounter = Counter.at("XE04GJUKPKOU669P92W3QG0WCVCJ4JOYVD")
</script>
</head>
<body>
<h1 id=”best”></h1>with
<h2 id=”bestcount”></h2>
<button onclick=”theCounter.like(‘Cake’)”>Cake!</button>
<button onclick=”theCounter.like(‘Reggae’)”>Reggae!</button>
<script>
l = document.getElementById(‘leader’)
lc = document.getElementById(‘leadercount’)
theCounter.NewBest(function(e, r) {
    l.innerHTML = r._what;
    lc.innerHTML = theCounter.count(r._what);
});
</script>
</body>
</html>
```