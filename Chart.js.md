### home

|||
|---|---|
| ■ [Basic](#Basic)||
| ■ [Click event on Chart item](#onClick)||

[home](#home)
### Basic
- Create the Canvas tag in html to hold the chart
```html
   <div style="height:300px;width:300px">
      <canvas id="ptrPieChart" height="200px" width="200px">Loading...</canvas>
   </div> 
```

- Plotting the Chart
```javascript
function barChart() {

     /*
       The Chart.pluginService.register below allow you to set the properties of chartArea like the backgroundColor
       chartArea: {
            backgroundColor: 'White'
      }
   */
    Chart.pluginService.register({
        beforeDraw: function (chart, easing) {
            if (chart.config.options.chartArea && chart.config.options.chartArea.backgroundColor) {
                var helpers = Chart.helpers;
                var ctx = chart.chart.ctx;
                var chartArea = chart.chartArea;
                ctx.save();
                ctx.fillStyle = chart.config.options.chartArea.backgroundColor;
                ctx.fillRect(chartArea.left, chartArea.top, chartArea.right - chartArea.left, chartArea.bottom - chartArea.top);
                ctx.restore();
            }
        }
    });

        /* the PageMethods was to get the data from the c# 
        [WebMethod]
        public static Tuple<List<string>, List<double>, List<double>, List<double>, List<double>> LoadChartBarOverall()
        {    
            mChartBarOverall data = new mChartBarOverall();//get the data from the database with sql request
            return new Tuple<List<string>, List<double>, List<double>, List<double>, List<double>>(
                data.arrayDate, 
                data.arrayAvrCycHrs,
                data.arrayAvrCav,
                data.arrayPtr,
                data.arrayNoPlan
            );
        }
         */
        PageMethods.LoadChartBarOverall(Success2, Ng2);
        function Success2(result) {
            //create the bar chart

            var ptr = result["Item4"];
            var noplan = result["Item5"];
            var opt = ptr.map(function (item, index) {
                // In this case item correspond to currentValue of array a, 
                // using index to get value from array b
                return item - noplan[index];
            })


            //Remove the zero data so it wont plot on the chart by setting it to "N/A"
            for (var i = 0; i < result["Item2"].length; i++) {
                if (result["Item2"][i] == 0) result["Item2"][i] = "N/A";
                if (result["Item3"][i] == 0) result["Item3"][i] = "N/A";
            }

            var ctx = document.getElementById('ptrBarChart').getContext('2d');
            var barChartData = {
                labels: result["Item1"],
                datasets: [
                    {
                        label: 'Cyc/Hour',
                        yAxisID: 'y-axis-2',
                        type: 'line',
                        borderColor: "red",
                        borderWidth: 2,
                        fill: false,
                        data: result["Item2"]
                    },
                    {
                        label: 'Cav Avg',
                        yAxisID: 'y-axis-2',
                        type: 'line',
                        borderDash: [10, 5],
                        borderColor: "blue",
                        borderWidth: 2,
                        fill: false,
                        data: result["Item3"]
                    },
                    {
                        label: 'No Plan',
                        backgroundColor: "#F7FF7B",
                        borderColor: "#000000",
                        borderWidth: 1,
                        type: 'bar',
                        data: result["Item5"]
                    },
                    {
                        label: 'Operate Rate',
                        backgroundColor: "#FFA2A2",
                        borderColor: "#000000",
                        borderWidth: 1,
                        type: 'bar',
                        data: opt
                    },
                    {
                        label: 'PTR',
                        type: 'line',
                        borderColor: "transparent",
                        borderWidth: 0,
                        fill: false,
                        data: result["Item4"],
                    },


                ]

            };
            var myBar = new Chart(ctx, {
                type: 'bar',
                data: barChartData,
                
                options: {
                    legend: {
                        display: true,
                        position: 'bottom',
                        labels: {
                            
                            fontColor: '#333',
                            boxWidth: 9,
                            fontColor: 'black',
                            fontFamily: '6px Montserrat',
                            usePointStyle: true,
                        }
                    },

                    skipNull: true,
                    title: {
                        display: true,
                        text: 'History Trend No Plan, Opt Rate, PTR & Cyc/H (' + document.getElementById('groupLists').value + ')'
                    },
                    tooltips: {
                        mode: 'index',
                        intersect: false
                    },
                    //responsive: true,
                    scales: {
                        offset: true,
                        x: {
                            gridLines: {
                                offsetGridLines: true
                            }
                        },
                        xAxes: [{
                            stacked: true,
                            ticks: {
                                autoSkip: true,
                            },
                            
                        }],
                        yAxes: [
                            {
                                stacked: true,
                                display: true,
                                position: 'left',
                                id: 'y-axis-1',
                                ticks: {
                                    beginAtZero: false,
                                    min: 0,
                                    max: 150,
                                    stepSize: 20,
                                    autoSkip: true,
                                    callback: function (value, index, values) {
                                        return value + '%';
                                    }
                                }
                            },
                            {
                                //stacked: false,
                                display: true,
                                position: 'right',
                                id: 'y-axis-2',
                                scaleLabel: {
                                    display: true,
                                    labelString: 'unit'
                                },
                                ticks: {
                                    beginAtZero: false,
                                    min: -50,
                                    max: 50,
                                    stepSize: 10,
                                    autoSkip: true,
                                    /* Include a dollar sign in the ticks
                                    callback: function (value, index, values) {
                                        return '$' + value;
                                    }
                                    */

                                }
                            }
                        ],
                    },
                    ///to set the css of the font of the label
                    plugins: { ////by adding the plugin chartjs-plugin-labels.js
                        labels: {
                            render: function (args) {
                                // skip the zero label
                                var val = parseFloat(args.value);
                                if (val < 1) return "";

                                return parseFloat(args.value).toFixed(1);
                            },
                            arc: true,
                            fontSize: 13,
                            fontColor: 'black',
                            position: 'outside'
                        }
                    },
                    responsive: false,
                    chartArea: {
                        backgroundColor: 'White'
                    }
                },

                

            });

        }
        function Ng2(error) {
            console.log(error);
        }

}

```

[home](#home)
### onClick
```javascript
     options: {
            hover: {
                  onHover: function (e) {
                     var point = this.getElementAtEvent(e);
                     if (point.length) e.target.style.cursor = "pointer";
                     else e.target.style.cursor = "default";
                  }
            },
            onClick: function(evt,item){
                 /*
                   var activePoint = this.getElementAtEvent(evt)[0];
                   var data = activePoint._chart.data;
                   var datasetIndex = activePoint._datasetIndex;
                   var label = data.datasets[datasetIndex].label;
                   var value = data.datasets[datasetIndex].data[activePoint._index];
                 */
                 if (item[0]._index < 4) {
                    document.getElementById("outputYear").value = this.data.labels[item[0]._index];
                    document.getElementById('btnChartPieOverall').click();
                 } else {
                     var m = this.data.labels[item[0]._index];
                     document.getElementById("outputMonth").value = m;
                     document.getElementById('btnChartPieOverall').click();
                 }
            },
      }
```


