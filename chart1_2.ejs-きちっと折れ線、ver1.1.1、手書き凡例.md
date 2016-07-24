<!DOCTYPE html>
<html>
  <head>
    <meta charset="UTF-8">
    <title><%= title %></title>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/1.1.1/Chart.min.js" type="text/javascript"></script>
    </script>


    <style>
      canvas{
      }
    </style>
    <meta http-equiv="X-UA-Compatible" content="IE=edge,chrome=1">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <meta name="format-detection" content="telephone=no">
    <title><% title %></title>
  </head>
  
  <body>
    <form action="/" method="get" class="back">
      <button type="submit">元のページへ戻る</button>
    </form>

    <!--%= labelI %><br>
	<%= interestingI %><br>
	<%= sosoI %><br>
	<%= sleepyI %><br-->
    <div id="chartArea">
      <div id="pieLegend" align="center">
	<a style="color:#ff69b4">■</a>興味ある　
	<a style="color:#5cdc5c">■</a>ふつう　
	<a style="color:#97bbcd">■</a>眠い
      </div>
      <canvas id="line-area" width="800" height="320">
	※表示にはcanvas要素を解釈可能なブラウザが必要です
      </canvas>
    </div>
    
    <script type="text/javascript">

      var label=[<%- labelI.time %>];//これだとカンマで区切られた1つの文字列だと認識されている
      var interesting= [<%- interestingI %>];
      var soso= [<%- sosoI %>];
      var sleepy= [<%- sleepyI %>];
      label= '<%- labelI %>'.split(',');//カンマで区切られた文字列を分解して配列にする

      var lineChartData = {
      labels : label,
      datasets : [
      {
      label: "興味ある",
      fillColor : "rgba(255,192,203,0.2)",
      strokeColor : "rgba(255,105,180,1)",
      pointColor : "rgba(255,105,180,1)",
      pointStrokeColor : "white",
      pointHighlightFill : "yellow",
      pointHighlightStroke : "red",
      data : interesting
      },
      {
      label: "ふつう",
      fillColor : "rgba(92,220,92,0.2)",
      strokeColor : "rgba(92,220,92,1)",
      pointColor : "rgba(92,220,92,1)",
      pointStrokeColor : "white",
      pointHighlightFill : "yellow",
      pointHighlightStroke : "green",
      data : soso
      },
      {
      label: "眠い",
      fillColor : "rgba(151,187,205,0.2)",
      strokeColor : "rgba(151,187,205,1)",
      pointColor : "rgba(151,187,205,1)",
      pointStrokeColor : "white",
      pointHighlightFill : "yellow",
      pointHighlightStroke : "blue",
      data : sleepy
      }
      ]

      };

      //オプションの設定
      var options= {
      responsive: true,
      bezierCurve : false,
      };
      
      window.onload = function(){
      var ctx = document.getElementById("line-area").getContext("2d");
      /*window.myLine*/var chart = new Chart(ctx).Line(lineChartData,options);
      };

    </script>
    
  </body>
  
</html>
