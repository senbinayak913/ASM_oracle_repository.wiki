# AWR (Automatic Workload Repository)

AWR is a performance monitoring tool that collects, processes, and stores database performance statistics in the database automatically.

It stores historical performance data in the AWR repository inside the database.

## Purpose

AWR helps DBAs to:

Analyze database performance

Identify bottlenecks

Compare database performance over time

Generate performance reports

## How AWR Works

Oracle automatically collects performance statistics.

A snapshot is taken every 60 minutes by default.

These snapshots store information about:

CPU usage

Wait events

SQL execution statistics

Memory usage

I/O statistics

These snapshots are stored in AWR tables in the SYSAUX tablespace

## How to generate awr report 
go to the location
/u01/app/oracle/product/19.0.0/dbhome_1/rdbms/admin

## login to database and run 


@awrrpt.sql


<img width="773" height="271" alt="image" src="https://github.com/user-attachments/assets/1da2d5bd-eea3-4a78-829f-8a0149f1b4cc" />

## choose the report file type -. html (default)

<img width="668" height="158" alt="image" src="https://github.com/user-attachments/assets/e7163a3b-7307-4409-bca9-50a7bbf2194e" />

## enter how days we want (2)
<img width="660" height="218" alt="image" src="https://github.com/user-attachments/assets/de0d8261-d153-4b57-b8aa-0df104e572d6" />

## enter statr and end time for report use snap_Id
<img width="776" height="288" alt="image" src="https://github.com/user-attachments/assets/6c94e263-45d1-4190-8904-7df5a0c9ddb4" />

## enter file name else it give a genarate a new name
<img width="740" height="166" alt="image" src="https://github.com/user-attachments/assets/89cbb085-8270-406f-8742-b65de401383b" />

## Report

<html lang="en">
    <head>
        <title>AWR Report for DB: PROD, Inst: prod, Snaps: 65-66</title>
        <style type="text/css">
            body.awr {
                font: bold 10pt Arial,Helvetica,Geneva,sans-serif;
                color: black;
                background: White;
            }

            pre.awr {
                font: 8pt Courier;
                color: black;
                background: White;
            }

            pre_sqltext.awr {
                white-space: pre-wrap;
            }

            h1.awr {
                font: bold 20pt Arial,Helvetica,Geneva,sans-serif;
                color: #336699;
                background-color: White;
                border-bottom: 1px solid #cccc99;
                margin-top: 0pt;
                margin-bottom: 0pt;
                padding: 0px 0px 0px 0px;
            }

            h2.awr {
                font: bold 18pt Arial,Helvetica,Geneva,sans-serif;
                color: #336699;
                background-color: White;
                margin-top: 4pt;
                margin-bottom: 0pt;
            }

            h3.awr {
                font: bold 16pt Arial,Helvetica,Geneva,sans-serif;
                color: #336699;
                background-color: White;
                margin-top: 4pt;
                margin-bottom: 0pt;
            }

            li.awr {
                font: 8pt Arial,Helvetica,Geneva,sans-serif;
                color: black;
                background: White;
            }

            th.awrnobg {
                font: bold 8pt Arial,Helvetica,Geneva,sans-serif;
                color: black;
                background: White;
                padding-left: 4px;
                padding-right: 4px;
                padding-bottom: 2px
            }

            th.awrbg {
                font: bold 8pt Arial,Helvetica,Geneva,sans-serif;
                color: White;
                background: #0066CC;
                padding-left: 4px;
                padding-right: 4px;
                padding-bottom: 2px
            }

            td.awrnc {
                font: 8pt Arial,Helvetica,Geneva,sans-serif;
                color: black;
                background: White;
                vertical-align: top;
            }

            td.awrc {
                font: 8pt Arial,Helvetica,Geneva,sans-serif;
                color: black;
                background: #FFFFCC;
                vertical-align: top;
            }

            td.awrnclb {
                font: 8pt Arial,Helvetica,Geneva,sans-serif;
                color: black;
                background: White;
                vertical-align: top;
                border-left: thin solid black;
            }

            td.awrncbb {
                font: 8pt Arial,Helvetica,Geneva,sans-serif;
                color: black;
                background: White;
                vertical-align: top;
                border-left: thin solid black;
                border-right: thin solid black;
            }

            td.awrncrb {
                font: 8pt Arial,Helvetica,Geneva,sans-serif;
                color: black;
                background: White;
                vertical-align: top;
                border-right: thin solid black;
            }

            td.awrcrb {
                font: 8pt Arial,Helvetica,Geneva,sans-serif;
                color: black;
                background: #FFFFCC;
                vertical-align: top;
                border-right: thin solid black;
            }

            td.awrclb {
                font: 8pt Arial,Helvetica,Geneva,sans-serif;
                color: black;
                background: #FFFFCC;
                vertical-align: top;
                border-left: thin solid black;
            }

            td.awrcbb {
                font: 8pt Arial,Helvetica,Geneva,sans-serif;
                color: black;
                background: #FFFFCC;
                vertical-align: top;
                border-left: thin solid black;
                border-right: thin solid black;
            }

            a.awr {
                font: bold 8pt Arial,Helvetica,sans-serif;
                color: #663300;
                vertical-align: top;
                margin-top: 0pt;
                margin-bottom: 0pt;
            }

            td.awrnct {
                font: 8pt Arial,Helvetica,Geneva,sans-serif;
                border-top: thin solid black;
                color: black;
                background: White;
                vertical-align: top;
            }

            td.awrct {
                font: 8pt Arial,Helvetica,Geneva,sans-serif;
                border-top: thin solid black;
                color: black;
                background: #FFFFCC;
                vertical-align: top;
            }

            td.awrnclbt {
                font: 8pt Arial,Helvetica,Geneva,sans-serif;
                color: black;
                background: White;
                vertical-align: top;
                border-top: thin solid black;
                border-left: thin solid black;
            }

            td.awrncbbt {
                font: 8pt Arial,Helvetica,Geneva,sans-serif;
                color: black;
                background: White;
                vertical-align: top;
                border-left: thin solid black;
                border-right: thin solid black;
                border-top: thin solid black;
            }

            td.awrncrbt {
                font: 8pt Arial,Helvetica,Geneva,sans-serif;
                color: black;
                background: White;
                vertical-align: top;
                border-top: thin solid black;
                border-right: thin solid black;
            }

            td.awrcrbt {
                font: 8pt Arial,Helvetica,Geneva,sans-serif;
                color: black;
                background: #FFFFCC;
                vertical-align: top;
                border-top: thin solid black;
                border-right: thin solid black;
            }

            td.awrclbt {
                font: 8pt Arial,Helvetica,Geneva,sans-serif;
                color: black;
                background: #FFFFCC;
                vertical-align: top;
                border-top: thin solid black;
                border-left: thin solid black;
            }

            td.awrcbbt {
                font: 8pt Arial,Helvetica,Geneva,sans-serif;
                color: black;
                background: #FFFFCC;
                vertical-align: top;
                border-top: thin solid black;
                border-left: thin solid black;
                border-right: thin solid black;
            }

            table.tdiff {
                border_collapse: collapse;
            }

            table.tscl {
                width: 600;
            }

            table.tscl tbody, table.tscl thead {
                display: block;
            }

            table.tscl thead tr th {
                height: 12px;
                line-height: 12px;
            }

            table.tscl tbody {
                height: 100px;
                overflow-y: auto;
                overflow-x: hidden;
            }

            table.tscl tbody td, thead th {
                width: 200;
            }

            .hidden {
                position: absolute;
                left: -10000px;
                top: auto;
                width: 1px;
                height: 1px;
                overflow: hidden;
            }

            .pad {
                margin-left: 17px;
            }

            .doublepad {
                margin-left: 34px;
            }
        </style>
    </head>
    <body class="awr">
        WARNING: Since the DB Time is less than one second, there was
         minimal foreground activity in the snapshot period.
         Some of the percentage values will be invalid.

<br/>
        <h1 class="awr">WORKLOAD REPOSITORY report for

</h1>
        <p/>
        <table border="0" width="600" class="tdiff" summary="This table displays database instance information">
            <tr>
                <th class="awrbg" scope="col">DB Name</th>
                <th class="awrbg" scope="col">DB Id</th>
                <th class="awrbg" scope="col">Unique Name</th>
                <th class="awrbg" scope="col">Role</th>
                <th class="awrbg" scope="col">Edition</th>
                <th class="awrbg" scope="col">Release</th>
                <th class="awrbg" scope="col">RAC</th>
                <th class="awrbg" scope="col">CDB</th>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>PROD</td>
                <td align="right" class='awrnc'>626857547</td>
                <td class='awrnc'>prod</td>
                <td class='awrnc'>PRIMARY</td>
                <td class='awrnc'>EE</td>
                <td class='awrnc'>19.0.0.0.0</td>
                <td class='awrnc'>NO</td>
                <td class='awrnc'>NO</td>
            </tr>
        </table>
        <p/>
        <p/>
        <table border="0" class="tdiff" summary="This table displays database instance information">
            <tr>
                <th class="awrbg" scope="col">Instance</th>
                <th class="awrbg" scope="col">Inst Num</th>
                <th class="awrbg" scope="col">Startup Time</th>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>prod</td>
                <td align="right" class='awrnc'>1</td>
                <td class='awrnc'>13-Mar-26 09:54</td>
            </tr>
        </table>
        <p/>
        <p/>
        <table border="0" width="600" class="tdiff" summary="This table displays host information">
            <tr>
                <th class="awrbg" scope="col">Host Name</th>
                <th class="awrbg" scope="col">Platform</th>
                <th class="awrbg" scope="col">CPUs</th>
                <th class="awrbg" scope="col">Cores</th>
                <th class="awrbg" scope="col">Sockets</th>
                <th class="awrbg" scope="col">Memory (GB)</th>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>localhost.localdomain</td>
                <td class='awrnc'>Linux x86 64-bit</td>
                <td align="right" class='awrnc'>1</td>
                <td align="right" class='awrnc'>1</td>
                <td align="right" class='awrnc'>1</td>
                <td align="right" class='awrnc'>3.47</td>
            </tr>
        </table>
        <p/>
        <table border="0" width="600" class="tdiff" summary="This table displays snapshot information">
            <tr>
                <th class="awrnobg" scope="col"></th>
                <th class="awrbg" scope="col">Snap Id</th>
                <th class="awrbg" scope="col">Snap Time</th>
                <th class="awrbg" scope="col">Sessions</th>
                <th class="awrbg" scope="col">Cursors/Session</th>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>Begin Snap:</td>
                <td align="right" class='awrnc'>65</td>
                <td align="center" class='awrnc'>13-Mar-26 11:30:50</td>
                <td align="right" class='awrnc'>54</td>
                <td align="right" class='awrnc'>1.3</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>End Snap:</td>
                <td align="right" class='awrc'>66</td>
                <td align="center" class='awrc'>13-Mar-26 12:30:31</td>
                <td align="right" class='awrc'>56</td>
                <td align="right" class='awrc'>1.4</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>Elapsed:</td>
                <td class='awrnc'>&#160;</td>
                <td align="center" class='awrnc'>59.68 (mins)</td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>DB Time:</td>
                <td class='awrc'>&#160;</td>
                <td align="center" class='awrc'>0.01 (mins)</td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>&#160;</td>
            </tr>
        </table>
        <p/>
        <h3 class="awr">
            <a class="awr" name="99999"></a>
            Report Summary
        </h3>
        <p/>
        Load Profile<p/>
        <table border="0" width="600" class="tdiff" summary="This table displays load profile">
            <tr>
                <th class="awrnobg" scope="col"></th>
                <th class="awrbg" scope="col">Per Second</th>
                <th class="awrbg" scope="col">Per Transaction</th>
                <th class="awrbg" scope="col">Per Exec</th>
                <th class="awrbg" scope="col">Per Call</th>
            </tr>
            <tr>
                <td scope="row" class='awrc'>DB Time(s):</td>
                <td align="right" class='awrc'>0.0</td>
                <td align="right" class='awrc'>0.0</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>0.00</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>DB CPU(s):</td>
                <td align="right" class='awrnc'>0.0</td>
                <td align="right" class='awrnc'>0.0</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>0.00</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>Background CPU(s):</td>
                <td align="right" class='awrc'>0.0</td>
                <td align="right" class='awrc'>0.6</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>0.00</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>Redo size (bytes):</td>
                <td align="right" class='awrnc'>1,247.9</td>
                <td align="right" class='awrnc'>178,754.9</td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>Logical read (blocks):</td>
                <td align="right" class='awrc'>10.1</td>
                <td align="right" class='awrc'>1,440.0</td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>Block changes:</td>
                <td align="right" class='awrnc'>4.1</td>
                <td align="right" class='awrnc'>584.1</td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>Physical read (blocks):</td>
                <td align="right" class='awrc'>0.2</td>
                <td align="right" class='awrc'>31.2</td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>Physical write (blocks):</td>
                <td align="right" class='awrnc'>0.4</td>
                <td align="right" class='awrnc'>52.0</td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>Read IO requests:</td>
                <td align="right" class='awrc'>0.1</td>
                <td align="right" class='awrc'>12.2</td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>Write IO requests:</td>
                <td align="right" class='awrnc'>0.2</td>
                <td align="right" class='awrnc'>26.5</td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>Read IO (MB):</td>
                <td align="right" class='awrc'>0.0</td>
                <td align="right" class='awrc'>0.2</td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>Write IO (MB):</td>
                <td align="right" class='awrnc'>0.0</td>
                <td align="right" class='awrnc'>0.4</td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>IM scan rows:</td>
                <td align="right" class='awrc'>0.0</td>
                <td align="right" class='awrc'>0.0</td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>Session Logical Read IM:</td>
                <td align="right" class='awrnc'>0.0</td>
                <td align="right" class='awrnc'>0.0</td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>User calls:</td>
                <td align="right" class='awrc'>0.0</td>
                <td align="right" class='awrc'>5.5</td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>Parses (SQL):</td>
                <td align="right" class='awrnc'>0.6</td>
                <td align="right" class='awrnc'>88.6</td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>Hard parses (SQL):</td>
                <td align="right" class='awrc'>0.1</td>
                <td align="right" class='awrc'>7.4</td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>SQL Work Area (MB):</td>
                <td align="right" class='awrnc'>0.0</td>
                <td align="right" class='awrnc'>1.5</td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>Logons:</td>
                <td align="right" class='awrc'>0.0</td>
                <td align="right" class='awrc'>1.5</td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>User logons:</td>
                <td align="right" class='awrnc'>0.0</td>
                <td align="right" class='awrnc'>0.0</td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>Executes (SQL):</td>
                <td align="right" class='awrc'>1.0</td>
                <td align="right" class='awrc'>140.9</td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>Rollbacks:</td>
                <td align="right" class='awrnc'>0.0</td>
                <td align="right" class='awrnc'>0.0</td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>Transactions:</td>
                <td align="right" class='awrc'>0.0</td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>&#160;</td>
            </tr>
        </table>
        <p/>
        Instance Efficiency Percentages (Target 100%)
<p/>
        <table border="0" width="600" class="tdiff" summary="This table displays instance efficiency percentages">
            <tr>
                <td scope="row" class='awrc'>Buffer Nowait %:</td>
                <td align="right" class='awrc'>99.99</td>
                <td class='awrc'>Redo NoWait %:</td>
                <td align="right" class='awrc'>100.00</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>Buffer  Hit   %:</td>
                <td align="right" class='awrnc'>97.84</td>
                <td class='awrnc'>In-memory Sort %:</td>
                <td align="right" class='awrnc'>100.00</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>Library Hit   %:</td>
                <td align="right" class='awrc'>91.96</td>
                <td class='awrc'>Soft Parse %:</td>
                <td align="right" class='awrc'>91.69</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>Execute to Parse %:</td>
                <td align="right" class='awrnc'>37.11</td>
                <td class='awrnc'>Latch Hit %:</td>
                <td align="right" class='awrnc'>100.00</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>Parse CPU to Parse Elapsd %:</td>
                <td align="right" class='awrc'>39.13</td>
                <td class='awrc'>% Non-Parse CPU:</td>
                <td align="right" class='awrc'>99.40</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>Flash Cache Hit %:</td>
                <td align="right" class='awrnc'>0.00</td>
            </tr>
        </table>
        <p/>
        Top 10 Foreground Events by Total Wait Time<p/>
        <ul></ul>
        <table border="0" width="600" class="tdiff" summary="This table displays top 10 wait events by total wait time">
            <tr>
                <th class="awrbg" scope="col">Event</th>
                <th class="awrbg" scope="col">Waits</th>
                <th class="awrbg" scope="col">Total Wait Time (sec)</th>
                <th class="awrbg" scope="col">Avg Wait</th>
                <th class="awrbg" scope="col">% DB time</th>
                <th class="awrbg" scope="col">Wait Class</th>
            </tr>
            <tr>
                <td scope="row" class='awrc'>log file sync</td>
                <td align="right" class='awrc'>14</td>
                <td align="right" class='awrc'>.1</td>
                <td align="right" class='awrc'>9.92ms</td>
                <td align="right" class='awrc'>39.2</td>
                <td class='awrc'>Commit</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>DB CPU</td>
                <td align="right" class='awrnc'>&#160;</td>
                <td align="right" class='awrnc'>.1</td>
                <td align="right" class='awrnc'>&#160;</td>
                <td align="right" class='awrnc'>33.3</td>
                <td class='awrnc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>db file sequential read</td>
                <td align="right" class='awrc'>13</td>
                <td align="right" class='awrc'>.1</td>
                <td align="right" class='awrc'>4.08ms</td>
                <td align="right" class='awrc'>14.9</td>
                <td class='awrc'>User I/O</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>db file parallel read</td>
                <td align="right" class='awrnc'>6</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>693.00us</td>
                <td align="right" class='awrnc'>1.2</td>
                <td class='awrnc'>User I/O</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>Disk file operations I/O</td>
                <td align="right" class='awrc'>15</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>40.13us</td>
                <td align="right" class='awrc'>.2</td>
                <td class='awrc'>User I/O</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>SQL*Net break/reset to client</td>
                <td align="right" class='awrnc'>12</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>44.42us</td>
                <td align="right" class='awrnc'>.2</td>
                <td class='awrnc'>Application</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>PGA memory operation</td>
                <td align="right" class='awrc'>29</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>8.66us</td>
                <td align="right" class='awrc'>.1</td>
                <td class='awrc'>Other</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>SQL*Net message to client</td>
                <td align="right" class='awrnc'>33</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>2.52us</td>
                <td align="right" class='awrnc'>.0</td>
                <td class='awrnc'>Network</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>index (re)build lock or pin object</td>
                <td align="right" class='awrc'>5</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>2.60us</td>
                <td align="right" class='awrc'>.0</td>
                <td class='awrc'>Administrative</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>asynch descriptor resize</td>
                <td align="right" class='awrnc'>1</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>9.00us</td>
                <td align="right" class='awrnc'>.0</td>
                <td class='awrnc'>Other</td>
            </tr>
        </table>
        <p/>
        <p/>
        Wait Classes by Total Wait Time<p/>
        <ul></ul>
        <table border="0" width="600" class="tdiff" summary="This table displays wait class statistics ordered by total wait time">
            <tr>
                <th class="awrbg" scope="col">Wait Class</th>
                <th class="awrbg" scope="col">Waits</th>
                <th class="awrbg" scope="col">Total Wait Time (sec)</th>
                <th class="awrbg" scope="col">Avg Wait Time</th>
                <th class="awrbg" scope="col">% DB time</th>
                <th class="awrbg" scope="col">Avg Active Sessions</th>
            </tr>
            <tr>
                <td scope="row" class='awrc'>System I/O</td>
                <td align="right" class='awrc'>9,367</td>
                <td align="right" class='awrc'>26</td>
                <td align="right" class='awrc'>2.73ms</td>
                <td align="right" class='awrc'>7.2E+03</td>
                <td align="right" class='awrc'>0.0</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>Other</td>
                <td align="right" class='awrnc'>1,107</td>
                <td align="right" class='awrnc'>5</td>
                <td align="right" class='awrnc'>4.54ms</td>
                <td align="right" class='awrnc'>1.4E+03</td>
                <td align="right" class='awrnc'>0.0</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>Scheduler</td>
                <td align="right" class='awrc'>32</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" class='awrc'>27.27ms</td>
                <td align="right" class='awrc'>246.3</td>
                <td align="right" class='awrc'>0.0</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>User I/O</td>
                <td align="right" class='awrnc'>443</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>1.01ms</td>
                <td align="right" class='awrnc'>125.9</td>
                <td align="right" class='awrnc'>0.0</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>Commit</td>
                <td align="right" class='awrc'>25</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>13.46ms</td>
                <td align="right" class='awrc'>95.0</td>
                <td align="right" class='awrc'>0.0</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>DB CPU</td>
                <td align="right" class='awrnc'>&#160;</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>&#160;</td>
                <td align="right" class='awrnc'>33.3</td>
                <td align="right" class='awrnc'>0.0</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>Configuration</td>
                <td align="right" class='awrc'>2</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>6.23ms</td>
                <td align="right" class='awrc'>3.5</td>
                <td align="right" class='awrc'>0.0</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>Concurrency</td>
                <td align="right" class='awrnc'>3</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>2.33ms</td>
                <td align="right" class='awrnc'>2.0</td>
                <td align="right" class='awrnc'>0.0</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>Application</td>
                <td align="right" class='awrc'>12</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>44.42us</td>
                <td align="right" class='awrc'>.2</td>
                <td align="right" class='awrc'>0.0</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>Network</td>
                <td align="right" class='awrnc'>35</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>2.40us</td>
                <td align="right" class='awrnc'>.0</td>
                <td align="right" class='awrnc'>0.0</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>Administrative</td>
                <td align="right" class='awrc'>5</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>2.60us</td>
                <td align="right" class='awrc'>.0</td>
                <td align="right" class='awrc'>0.0</td>
            </tr>
        </table>
        <p/>
        Host CPU
<p/>
        <table border="0" width="600" class="tdiff" summary="This table displays system load statistics">
            <tr>
                <th class="awrbg" scope="col">CPUs</th>
                <th class="awrbg" scope="col">Cores</th>
                <th class="awrbg" scope="col">Sockets</th>
                <th class="awrbg" scope="col">Load Average Begin</th>
                <th class="awrbg" scope="col">Load Average End</th>
                <th class="awrbg" scope="col">%User</th>
                <th class="awrbg" scope="col">%System</th>
                <th class="awrbg" scope="col">%WIO</th>
                <th class="awrbg" scope="col">%Idle</th>
            </tr>
            <tr>
                <td align="right" class='awrc'>1</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" class='awrc'>0.15</td>
                <td align="right" class='awrc'>0.62</td>
                <td align="right" class='awrc'>0.3</td>
                <td align="right" class='awrc'>0.7</td>
                <td align="right" class='awrc'>0.4</td>
                <td align="right" class='awrc'>89.2</td>
            </tr>
        </table>
        <p/>
        Instance CPU
<p/>
        <table border="0" width="600" class="tdiff" summary="This table displays CPU usage and wait statistics">
            <tr>
                <th class="awrbg" scope="col">%Total CPU</th>
                <th class="awrbg" scope="col">%Busy CPU</th>
                <th class="awrbg" scope="col">%DB time waiting for CPU (Resource Manager)</th>
            </tr>
            <tr>
                <td align="right" class='awrc'>0.5</td>
                <td align="right" class='awrc'>4.4</td>
                <td align="right" class='awrc'>242.7</td>
            </tr>
        </table>
        <p/>
        IO Profile<p/>
        <table border="0" width="600" class="tdiff" summary="This table displays IO profile">
            <tr>
                <th class="awrnobg" scope="col"></th>
                <th class="awrbg" scope="col">Read+Write Per Second</th>
                <th class="awrbg" scope="col">Read per Second</th>
                <th class="awrbg" scope="col">Write Per Second</th>
            </tr>
            <tr>
                <td scope="row" class='awrc'>Total Requests:</td>
                <td align="right" class='awrc'>3.1</td>
                <td align="right" class='awrc'>2.2</td>
                <td align="right" class='awrc'>1.0</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>Database Requests:</td>
                <td align="right" class='awrnc'>0.3</td>
                <td align="right" class='awrnc'>0.1</td>
                <td align="right" class='awrnc'>0.2</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>Optimized Requests:</td>
                <td align="right" class='awrc'>0.0</td>
                <td align="right" class='awrc'>0.0</td>
                <td align="right" class='awrc'>0.0</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>Redo Requests:</td>
                <td align="right" class='awrnc'>0.1</td>
                <td align="right" class='awrnc'>0.0</td>
                <td align="right" class='awrnc'>0.1</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>Total (MB):</td>
                <td align="right" class='awrc'>0.1</td>
                <td align="right" class='awrc'>0.0</td>
                <td align="right" class='awrc'>0.0</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>Database (MB):</td>
                <td align="right" class='awrnc'>0.0</td>
                <td align="right" class='awrnc'>0.0</td>
                <td align="right" class='awrnc'>0.0</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>Optimized Total (MB):</td>
                <td align="right" class='awrc'>0.0</td>
                <td align="right" class='awrc'>0.0</td>
                <td align="right" class='awrc'>0.0</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>Redo (MB):</td>
                <td align="right" class='awrnc'>0.0</td>
                <td align="right" class='awrnc'>0.0</td>
                <td align="right" class='awrnc'>0.0</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>Database (blocks):</td>
                <td align="right" class='awrc'>0.6</td>
                <td align="right" class='awrc'>0.2</td>
                <td align="right" class='awrc'>0.4</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>Via Buffer Cache (blocks):</td>
                <td align="right" class='awrnc'>0.6</td>
                <td align="right" class='awrnc'>0.2</td>
                <td align="right" class='awrnc'>0.4</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>Direct (blocks):</td>
                <td align="right" class='awrc'>0.0</td>
                <td align="right" class='awrc'>0.0</td>
                <td align="right" class='awrc'>0.0</td>
            </tr>
        </table>
        <p/>
        Memory Statistics
<p/>
        <table border="0" width="600" class="tdiff" summary="This table displays memory statistics">
            <tr>
                <th class="awrbg" scope="col"></th>
                <th class="awrbg" scope="col">Begin</th>
                <th class="awrbg" scope="col">End</th>
            </tr>
            <tr>
                <td scope="row" class='awrc'>Host Mem (MB):</td>
                <td align="right" class='awrc'>3,551.7</td>
                <td align="right" class='awrc'>3,551.7</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>SGA use (MB):</td>
                <td align="right" class='awrnc'>816.0</td>
                <td align="right" class='awrnc'>816.0</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>PGA use (MB):</td>
                <td align="right" class='awrc'>257.7</td>
                <td align="right" class='awrc'>262.4</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>% Host Mem used for SGA+PGA:</td>
                <td align="right" class='awrc'>30.23</td>
                <td align="right" class='awrc'>30.36</td>
            </tr>
        </table>
        <p/>
        Cache Sizes
<p/>
        <table border="0" width="600" class="tdiff" summary="This table displays cache sizes and other statistics for
                    different types of cache">
            <tr>
                <th class="awrnobg" scope="col"></th>
                <th class="awrbg" scope="col">Begin</th>
                <th class="awrbg" scope="col">End</th>
                <th class="awrnobg" scope="col"></th>
                <th class="awrnobg" scope="col"></th>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>Buffer Cache:</td>
                <td align="right" class='awrnc'>320M</td>
                <td align="right" class='awrnc'>320M</td>
                <td class='awrnc'>Std Block Size:</td>
                <td align="right" class='awrnc'>8K</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>Shared Pool Size:</td>
                <td align="right" class='awrc'>259M</td>
                <td align="right" class='awrc'>258M</td>
                <td class='awrc'>Log Buffer:</td>
                <td align="right" class='awrc'>7,692K</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>In-Memory Area:</td>
                <td align="right" class='awrnc'>0M</td>
                <td align="right" class='awrnc'>0M</td>
            </tr>
        </table>
        <p/>
        Shared Pool Statistics
<p/>
        <table border="0" width="600" class="tdiff" summary="This table displays shared pool statistics">
            <tr>
                <th class="awrnobg" scope="col"></th>
                <th class="awrbg" scope="col">Begin</th>
                <th class="awrbg" scope="col">End</th>
            </tr>
            <tr>
                <td scope="row" class='awrc'>Memory Usage %:</td>
                <td align="right" class='awrc'>90.79</td>
                <td align="right" class='awrc'>90.57</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>% SQL with executions &gt;1:</td>
                <td align="right" class='awrnc'>66.08</td>
                <td align="right" class='awrnc'>81.52</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>% Memory for SQL w/exec &gt;1:</td>
                <td align="right" class='awrc'>62.99</td>
                <td align="right" class='awrc'>75.94</td>
            </tr>
        </table>
        <p/>
        <a class="awr" name="top"></a>
        <h2 class="awr">Main Report
</h2>
        <ul>
            <li class="awr">
                <a class="awr" href="#99999">Report Summary</a>
            </li>
            <li class="awr">
                <a class="awr" href="#21">Wait Events Statistics</a>
            </li>
            <li class="awr">
                <a class="awr" href="#22">SQL Statistics</a>
            </li>
            <li class="awr">
                <a class="awr" href="#23">Instance Activity Statistics</a>
            </li>
            <li class="awr">
                <a class="awr" href="#24">IO Stats</a>
            </li>
            <li class="awr">
                <a class="awr" href="#25">Buffer Pool Statistics</a>
            </li>
            <li class="awr">
                <a class="awr" href="#26">Advisory Statistics</a>
            </li>
            <li class="awr">
                <a class="awr" href="#27">Wait Statistics</a>
            </li>
            <li class="awr">
                <a class="awr" href="#28">Undo Statistics</a>
            </li>
            <li class="awr">
                <a class="awr" href="#29">Latch Statistics</a>
            </li>
            <li class="awr">
                <a class="awr" href="#30">Segment Statistics</a>
            </li>
            <li class="awr">
                <a class="awr" href="#4700">Dictionary Cache Statistics</a>
            </li>
            <li class="awr">
                <a class="awr" href="#4900">Library Cache Statistics</a>
            </li>
            <li class="awr">
                <a class="awr" href="#33">Memory Statistics</a>
            </li>
            <li class="awr">
                <a class="awr" href="#39">Replication Statistics (GoldenGate, XStream)</a>
            </li>
            <li class="awr">
                <a class="awr" href="#34">Advanced Queuing</a>
            </li>
            <li class="awr">
                <a class="awr" href="#6700">Resource Limit Statistics</a>
            </li>
            <li class="awr">
                <a class="awr" href="#37">Shared Server Statistics</a>
            </li>
            <li class="awr">
                <a class="awr" href="#36">Initialization Parameters</a>
            </li>
            <li class="awr">
                <a class="awr" href="#42">Active Session History (ASH) Report</a>
            </li>
            <li class="awr">
                <a class="awr" href="#99995">ADDM Reports</a>
            </li>
        </ul>
        <br/>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <p/>
        <a class="awr" name="21"></a>
        <h2 class="awr">Wait Events Statistics
</h2>
        <ul>
            <li class="awr">
                <a class="awr" href="#1500">Time Model Statistics</a>
            </li>
            <li class="awr">
                <a class="awr" href="#1600">Operating System Statistics</a>
            </li>
            <li class="awr">
                <a class="awr" href="#1610">Operating System Statistics - Detail</a>
            </li>
            <li class="awr">
                <a class="awr" href="#210">Foreground Wait Class</a>
            </li>
            <li class="awr">
                <a class="awr" href="#100">Foreground Wait Events</a>
            </li>
            <li class="awr">
                <a class="awr" href="#300">Background Wait Events</a>
            </li>
            <li class="awr">
                <a class="awr" href="#7400">Wait Event Histogram</a>
            </li>
            <li class="awr">
                <a class="awr" href="#7405">Wait Event Histogram (up to 64 us)</a>
            </li>
            <li class="awr">
                <a class="awr" href="#7410">Wait Event Histogram (up to 32 ms)</a>
            </li>
            <li class="awr">
                <a class="awr" href="#7420">Wait Event Histogram (up to 2 sec)</a>
            </li>
            <li class="awr">
                <a class="awr" href="#7430">Wait Event Histogram (up to 2 min)</a>
            </li>
            <li class="awr">
                <a class="awr" href="#7440">Wait Event Histogram (up to 1 hr)</a>
            </li>
            <li class="awr">
                <a class="awr" href="#5800">Service Statistics</a>
            </li>
            <li class="awr">
                <a class="awr" href="#5820">Service Wait Class Stats</a>
            </li>
            <li class="awr">
                <a class="awr" href="#5840">Top 10 Channel Waits</a>
            </li>
            <li class="awr">
                <a class="awr" href="#2310">Top Process Types by Wait Class</a>
            </li>
            <li class="awr">
                <a class="awr" href="#2320">Top Process Types by CPU Used</a>
            </li>
        </ul>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <a class="awr" name="1500"></a>
        <h3 class="awr">Time Model Statistics</h3>
        <ul>
            <li class="awr">DB Time represents total time in user calls</li>
            <li class="awr">DB CPU represents CPU time of foreground processes</li>
            <li class="awr">Total CPU Time represents foreground and background processes</li>
            <li class="awr">Statistics including the word "background" measure background process
   time, therefore do not contribute to the DB time statistic</li>
            <li class="awr">Ordered by % of DB time in descending order, followed by Statistic Name</li>
        </ul>
        <table border="0" class="tdiff" summary="This table displays different time model statistics. For each statistic, time and % of DB time are displayed">
            <tr>
                <th class="awrbg" scope="col">Statistic Name</th>
                <th class="awrbg" scope="col">Time (s)</th>
                <th class="awrbg" scope="col">% of  DB Time</th>
                <th class="awrbg" scope="col">% of Total CPU Time</th>
            </tr>
            <tr>
                <td scope="row" class='awrc'>sql execute elapsed time</td>
                <td align="right" class='awrc'>0.16</td>
                <td align="right" class='awrc'>43.96</td>
                <td align="right" class='awrc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>DB CPU</td>
                <td align="right" class='awrnc'>0.12</td>
                <td align="right" class='awrnc'>33.35</td>
                <td align="right" class='awrnc'>0.78</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>parse time elapsed</td>
                <td align="right" class='awrc'>0.08</td>
                <td align="right" class='awrc'>21.31</td>
                <td align="right" class='awrc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>hard parse elapsed time</td>
                <td align="right" class='awrnc'>0.07</td>
                <td align="right" class='awrnc'>18.49</td>
                <td align="right" class='awrnc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>hard parse (sharing criteria) elapsed time</td>
                <td align="right" class='awrc'>0.04</td>
                <td align="right" class='awrc'>11.68</td>
                <td align="right" class='awrc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>connection management call elapsed time</td>
                <td align="right" class='awrnc'>0.02</td>
                <td align="right" class='awrnc'>5.12</td>
                <td align="right" class='awrnc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>failed parse elapsed time</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>0.94</td>
                <td align="right" class='awrc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>PL/SQL execution elapsed time</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>0.08</td>
                <td align="right" class='awrnc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>repeated bind elapsed time</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>0.02</td>
                <td align="right" class='awrc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>DB time</td>
                <td align="right" class='awrnc'>0.35</td>
                <td align="right" class='awrnc'>&#160;</td>
                <td align="right" class='awrnc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>background elapsed time</td>
                <td align="right" class='awrc'>66.70</td>
                <td align="right" class='awrc'>&#160;</td>
                <td align="right" class='awrc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>background cpu time</td>
                <td align="right" class='awrnc'>15.00</td>
                <td align="right" class='awrnc'>&#160;</td>
                <td align="right" class='awrnc'>99.22</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>total CPU time</td>
                <td align="right" class='awrc'>15.12</td>
                <td align="right" class='awrc'>&#160;</td>
                <td align="right" class='awrc'>&#160;</td>
            </tr>
        </table>
        <p/>
        <hr align="left" width="20%"/>
        <p/>
        <a class="awr" href="#21">Back to Wait Events Statistics</a>
        <br/>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <a class="awr" name="1600"></a>
        <h3 class="awr">Operating System Statistics</h3>
        <ul>
            <li class="awr">*TIME statistic values are diffed.      All others display actual values.  End Value is displayed if different </li>
            <li class="awr">ordered by statistic type (CPU Use, Virtual Memory, Hardware Config), Name</li>
        </ul>
        <table border="0" class="tdiff" summary="This table displays operating systems statistics. For each statistic, actual value is displayed. If the end value is different, it is also displayed">
            <tr>
                <th class="awrbg" scope="col">Statistic</th>
                <th class="awrbg" scope="col">Value</th>
                <th class="awrbg" scope="col">End Value</th>
            </tr>
            <tr>
                <td scope="row" class='awrc'>FREE_MEMORY_BYTES</td>
                <td align="right" class='awrc'>402,104,320</td>
                <td align="right" class='awrc'>366,817,280</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>INACTIVE_MEMORY_BYTES</td>
                <td align="right" class='awrnc'>753,692,672</td>
                <td align="right" class='awrnc'>737,431,552</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>SWAP_FREE_BYTES</td>
                <td align="right" class='awrc'>4,155,752,448</td>
                <td align="right" class='awrc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>BUSY_TIME</td>
                <td align="right" class='awrnc'>34,522</td>
                <td align="right" class='awrnc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>IDLE_TIME</td>
                <td align="right" class='awrc'>285,366</td>
                <td align="right" class='awrc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>IOWAIT_TIME</td>
                <td align="right" class='awrnc'>1,345</td>
                <td align="right" class='awrnc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>NICE_TIME</td>
                <td align="right" class='awrc'>1,644</td>
                <td align="right" class='awrc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>SYS_TIME</td>
                <td align="right" class='awrnc'>2,265</td>
                <td align="right" class='awrnc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>USER_TIME</td>
                <td align="right" class='awrc'>816</td>
                <td align="right" class='awrc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>LOAD</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>1</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>RSRC_MGR_CPU_WAIT_TIME</td>
                <td align="right" class='awrc'>86</td>
                <td align="right" class='awrc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>VM_IN_BYTES</td>
                <td align="right" class='awrnc'>32,768</td>
                <td align="right" class='awrnc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>VM_OUT_BYTES</td>
                <td align="right" class='awrc'>131,072</td>
                <td align="right" class='awrc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>PHYSICAL_MEMORY_BYTES</td>
                <td align="right" class='awrnc'>3,724,201,984</td>
                <td align="right" class='awrnc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>NUM_CPUS</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" class='awrc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>NUM_CPU_CORES</td>
                <td align="right" class='awrnc'>1</td>
                <td align="right" class='awrnc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>NUM_CPU_SOCKETS</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" class='awrc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>GLOBAL_RECEIVE_SIZE_MAX</td>
                <td align="right" class='awrnc'>4,194,304</td>
                <td align="right" class='awrnc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>GLOBAL_SEND_SIZE_MAX</td>
                <td align="right" class='awrc'>1,048,576</td>
                <td align="right" class='awrc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>TCP_RECEIVE_SIZE_DEFAULT</td>
                <td align="right" class='awrnc'>131,072</td>
                <td align="right" class='awrnc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>TCP_RECEIVE_SIZE_MAX</td>
                <td align="right" class='awrc'>6,291,456</td>
                <td align="right" class='awrc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>TCP_RECEIVE_SIZE_MIN</td>
                <td align="right" class='awrnc'>4,096</td>
                <td align="right" class='awrnc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>TCP_SEND_SIZE_DEFAULT</td>
                <td align="right" class='awrc'>16,384</td>
                <td align="right" class='awrc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>TCP_SEND_SIZE_MAX</td>
                <td align="right" class='awrnc'>4,194,304</td>
                <td align="right" class='awrnc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>TCP_SEND_SIZE_MIN</td>
                <td align="right" class='awrc'>4,096</td>
                <td align="right" class='awrc'>&#160;</td>
            </tr>
        </table>
        <p/>
        <hr align="left" width="20%"/>
        <p/>
        <a class="awr" href="#21">Back to Wait Events Statistics</a>
        <br/>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <a class="awr" name="1610"></a>
        <h3 class="awr">Operating System Statistics - Detail</h3>
        <ul></ul>
        <table border="0" class="tdiff" summary="This table displays some detailed operating systems statistics. load, % busy , % user, % sys, % idle, % iowait are displayed for begin and end snap time">
            <tr>
                <th class="awrbg" scope="col">Snap Time</th>
                <th class="awrbg" scope="col">Load</th>
                <th class="awrbg" scope="col">%busy</th>
                <th class="awrbg" scope="col">%user</th>
                <th class="awrbg" scope="col">%sys</th>
                <th class="awrbg" scope="col">%idle</th>
                <th class="awrbg" scope="col">%iowait</th>
            </tr>
            <tr>
                <td scope="row" class='awrc'>13-Mar 11:30:50</td>
                <td align="right" class='awrc'>0.15</td>
                <td align="right" class='awrc'>&#160;</td>
                <td align="right" class='awrc'>&#160;</td>
                <td align="right" class='awrc'>&#160;</td>
                <td align="right" class='awrc'>&#160;</td>
                <td align="right" class='awrc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>13-Mar 12:30:31</td>
                <td align="right" class='awrnc'>0.62</td>
                <td align="right" class='awrnc'>10.79</td>
                <td align="right" class='awrnc'>0.26</td>
                <td align="right" class='awrnc'>0.71</td>
                <td align="right" class='awrnc'>89.21</td>
                <td align="right" class='awrnc'>0.42</td>
            </tr>
        </table>
        <p/>
        <hr align="left" width="20%"/>
        <p/>
        <a class="awr" href="#21">Back to Wait Events Statistics</a>
        <br/>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <a class="awr" name="210"></a>
        <h3 class="awr">Foreground Wait Class</h3>
        <ul>
            <li class="awr">s  - second, ms - millisecond, us - microsecond, ns - nanosecond </li>
            <li class="awr">ordered by wait time desc, waits desc </li>
            <li class="awr">%Timeouts: value of 0 indicates value was &lt;.5%.  Value of null is truly 0</li>
            <li class="awr">Captured Time accounts for         89.1%  of Total DB time            .35 (s)</li>
            <li class="awr">Total FG Wait Time:                  .20 (s)  DB CPU time:            .12 (s)</li>
        </ul>
        <table border="0" class="tdiff" summary="This table displays foreground wait class statistics">
            <tr>
                <th class="awrbg" scope="col">Wait Class</th>
                <th class="awrbg" scope="col">Waits</th>
                <th class="awrbg" scope="col">%Time -outs</th>
                <th class="awrbg" scope="col">Total Wait Time (s)</th>
                <th class="awrbg" scope="col">Avg wait</th>
                <th class="awrbg" scope="col">%DB time</th>
            </tr>
            <tr>
                <td scope="row" class='awrc'>Commit</td>
                <td align="right" class='awrc'>14</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>9.92ms</td>
                <td align="right" class='awrc'>39.19</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>DB CPU</td>
                <td align="right" class='awrnc'>&#160;</td>
                <td align="right" class='awrnc'>&#160;</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>&#160;</td>
                <td align="right" class='awrnc'>33.35</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>User I/O</td>
                <td align="right" class='awrc'>34</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>1.70ms</td>
                <td align="right" class='awrc'>16.29</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>Application</td>
                <td align="right" class='awrnc'>12</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>44.42us</td>
                <td align="right" class='awrnc'>0.15</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>Other</td>
                <td align="right" class='awrc'>30</td>
                <td align="right" class='awrc'>3</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>8.67us</td>
                <td align="right" class='awrc'>0.07</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>Network</td>
                <td align="right" class='awrnc'>33</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>2.52us</td>
                <td align="right" class='awrnc'>0.02</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>Administrative</td>
                <td align="right" class='awrc'>5</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>2.60us</td>
                <td align="right" class='awrc'>0.00</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>Concurrency</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>&#160;</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>&#160;</td>
                <td align="right" class='awrnc'>0.00</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>Configuration</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>&#160;</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>&#160;</td>
                <td align="right" class='awrc'>0.00</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>Scheduler</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>&#160;</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>&#160;</td>
                <td align="right" class='awrnc'>0.00</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>System I/O</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>&#160;</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>&#160;</td>
                <td align="right" class='awrc'>0.00</td>
            </tr>
        </table>
        <p/>
        <hr align="left" width="20%"/>
        <p/>
        <a class="awr" href="#21">Back to Wait Events Statistics</a>
        <br/>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <a class="awr" name="100"></a>
        <h3 class="awr">Foreground Wait Events</h3>
        <ul>
            <li class="awr">s  - second, ms - millisecond, us - microsecond, ns - nanosecond </li>
            <li class="awr">Only events with Total Wait Time (s) &gt;= .001 are shown </li>
            <li class="awr">ordered by wait time desc, waits desc (idle events last) </li>
            <li class="awr">%Timeouts: value of 0 indicates value was &lt;.5%.  Value of null is truly 0</li>
        </ul>
        <table border="0" class="tdiff" summary="This table displays Foreground Wait Events and their wait statistics">
            <tr>
                <th class="awrbg" scope="col">Event</th>
                <th class="awrbg" scope="col">Waits</th>
                <th class="awrbg" scope="col">%Time -outs</th>
                <th class="awrbg" scope="col">Total Wait Time (s)</th>
                <th class="awrbg" scope="col">Avg wait</th>
                <th class="awrbg" scope="col">Waits /txn</th>
                <th class="awrbg" scope="col">% DB time</th>
            </tr>
            <tr>
                <td scope="row" class='awrc'>log file sync</td>
                <td align="right" class='awrc'>14</td>
                <td align="right" class='awrc'>&#160;</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>9.92ms</td>
                <td align="right" class='awrc'>0.56</td>
                <td align="right" class='awrc'>39.19</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>db file sequential read</td>
                <td align="right" class='awrnc'>13</td>
                <td align="right" class='awrnc'>&#160;</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>4.08ms</td>
                <td align="right" class='awrnc'>0.52</td>
                <td align="right" class='awrnc'>14.95</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>db file parallel read</td>
                <td align="right" class='awrc'>6</td>
                <td align="right" class='awrc'>&#160;</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>693.00us</td>
                <td align="right" class='awrc'>0.24</td>
                <td align="right" class='awrc'>1.17</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>SQL*Net message from client</td>
                <td align="right" class='awrnc'>32</td>
                <td align="right" class='awrnc'>&#160;</td>
                <td align="right" class='awrnc'>9,384</td>
                <td align="right" class='awrnc'>293.24 s</td>
                <td align="right" class='awrnc'>1.28</td>
                <td align="right" class='awrnc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>watchdog main loop</td>
                <td align="right" class='awrc'>2,130</td>
                <td align="right" class='awrc'>&#160;</td>
                <td align="right" class='awrc'>7,164</td>
                <td align="right" class='awrc'>3363.51ms</td>
                <td align="right" class='awrc'>85.20</td>
                <td align="right" class='awrc'>&#160;</td>
            </tr>
        </table>
        <p/>
        <hr align="left" width="20%"/>
        <p/>
        <a class="awr" href="#21">Back to Wait Events Statistics</a>
        <br/>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <a class="awr" name="300"></a>
        <h3 class="awr">Background Wait Events</h3>
        <ul>
            <li class="awr">ordered by wait time desc, waits desc (idle events last) </li>
            <li class="awr">Only events with Total Wait Time (s) &gt;= .001 are shown </li>
            <li class="awr">%Timeouts: value of 0 indicates value was &lt;.5%.  Value of null is truly 0</li>
        </ul>
        <table border="0" class="tdiff" summary="This table displays background wait events statistics">
            <tr>
                <th class="awrbg" scope="col">Event</th>
                <th class="awrbg" scope="col">Waits</th>
                <th class="awrbg" scope="col">%Time -outs</th>
                <th class="awrbg" scope="col">Total Wait Time (s)</th>
                <th class="awrbg" scope="col">Avg wait</th>
                <th class="awrbg" scope="col">Waits /txn</th>
                <th class="awrbg" scope="col">% bg time</th>
            </tr>
            <tr>
                <td scope="row" class='awrc'>control file parallel write</td>
                <td align="right" class='awrc'>1,266</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>21</td>
                <td align="right" class='awrc'>16.45ms</td>
                <td align="right" class='awrc'>50.64</td>
                <td align="right" class='awrc'>31.23</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>oracle thread bootstrap</td>
                <td align="right" class='awrnc'>30</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>4</td>
                <td align="right" class='awrnc'>119.16ms</td>
                <td align="right" class='awrnc'>1.20</td>
                <td align="right" class='awrnc'>5.36</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>db file async I/O submit</td>
                <td align="right" class='awrc'>651</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>3</td>
                <td align="right" class='awrc'>4.06ms</td>
                <td align="right" class='awrc'>26.04</td>
                <td align="right" class='awrc'>3.97</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>log file parallel write</td>
                <td align="right" class='awrnc'>193</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>1</td>
                <td align="right" class='awrnc'>7.26ms</td>
                <td align="right" class='awrnc'>7.72</td>
                <td align="right" class='awrnc'>2.10</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>os thread creation</td>
                <td align="right" class='awrc'>30</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" class='awrc'>39.85ms</td>
                <td align="right" class='awrc'>1.20</td>
                <td align="right" class='awrc'>1.79</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>resmgr:cpu quantum</td>
                <td align="right" class='awrnc'>32</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>1</td>
                <td align="right" class='awrnc'>27.27ms</td>
                <td align="right" class='awrnc'>1.28</td>
                <td align="right" class='awrnc'>1.31</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>flashback log file write</td>
                <td align="right" class='awrc'>61</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" class='awrc'>10.28ms</td>
                <td align="right" class='awrc'>2.44</td>
                <td align="right" class='awrc'>0.94</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>db file sequential read</td>
                <td align="right" class='awrnc'>281</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>849.74us</td>
                <td align="right" class='awrnc'>11.24</td>
                <td align="right" class='awrnc'>0.36</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>log file sync</td>
                <td align="right" class='awrc'>11</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>17.97ms</td>
                <td align="right" class='awrc'>0.44</td>
                <td align="right" class='awrc'>0.30</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>AQ Background Master: slave start</td>
                <td align="right" class='awrnc'>2</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>78.91ms</td>
                <td align="right" class='awrnc'>0.08</td>
                <td align="right" class='awrnc'>0.24</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>db file scattered read</td>
                <td align="right" class='awrc'>33</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>1.59ms</td>
                <td align="right" class='awrc'>1.32</td>
                <td align="right" class='awrc'>0.08</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>direct path write</td>
                <td align="right" class='awrnc'>12</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>4.24ms</td>
                <td align="right" class='awrnc'>0.48</td>
                <td align="right" class='awrnc'>0.08</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>control file sequential read</td>
                <td align="right" class='awrc'>7,192</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>6.57us</td>
                <td align="right" class='awrc'>287.68</td>
                <td align="right" class='awrc'>0.07</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>db file parallel read</td>
                <td align="right" class='awrnc'>32</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>1.27ms</td>
                <td align="right" class='awrnc'>1.28</td>
                <td align="right" class='awrnc'>0.06</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>ADR block file read</td>
                <td align="right" class='awrc'>14</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>2.18ms</td>
                <td align="right" class='awrc'>0.56</td>
                <td align="right" class='awrc'>0.05</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>LGWR wait for redo copy</td>
                <td align="right" class='awrnc'>1</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>20.81ms</td>
                <td align="right" class='awrnc'>0.04</td>
                <td align="right" class='awrnc'>0.03</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>latch free</td>
                <td align="right" class='awrc'>25</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>521.72us</td>
                <td align="right" class='awrc'>1.00</td>
                <td align="right" class='awrc'>0.02</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>undo segment extension</td>
                <td align="right" class='awrnc'>2</td>
                <td align="right" class='awrnc'>100</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>6.23ms</td>
                <td align="right" class='awrnc'>0.08</td>
                <td align="right" class='awrnc'>0.02</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>KSV master wait</td>
                <td align="right" class='awrc'>274</td>
                <td align="right" class='awrc'>100</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>37.30us</td>
                <td align="right" class='awrc'>10.96</td>
                <td align="right" class='awrc'>0.02</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>ADR block file write</td>
                <td align="right" class='awrnc'>3</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>2.28ms</td>
                <td align="right" class='awrnc'>0.12</td>
                <td align="right" class='awrnc'>0.01</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>latch: cache buffers lru chain</td>
                <td align="right" class='awrc'>3</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>2.10ms</td>
                <td align="right" class='awrc'>0.12</td>
                <td align="right" class='awrc'>0.01</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>PGA memory operation</td>
                <td align="right" class='awrnc'>647</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>8.37us</td>
                <td align="right" class='awrnc'>25.88</td>
                <td align="right" class='awrnc'>0.01</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>buffer busy waits</td>
                <td align="right" class='awrc'>2</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>2.23ms</td>
                <td align="right" class='awrc'>0.08</td>
                <td align="right" class='awrc'>0.01</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>reliable message</td>
                <td align="right" class='awrnc'>11</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>359.18us</td>
                <td align="right" class='awrnc'>0.44</td>
                <td align="right" class='awrnc'>0.01</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>flashback log file sync</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>3.54ms</td>
                <td align="right" class='awrc'>0.04</td>
                <td align="right" class='awrc'>0.01</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>latch: cache buffers chains</td>
                <td align="right" class='awrnc'>1</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>2.52ms</td>
                <td align="right" class='awrnc'>0.04</td>
                <td align="right" class='awrnc'>0.00</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>Disk file operations I/O</td>
                <td align="right" class='awrc'>49</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>43.10us</td>
                <td align="right" class='awrc'>1.96</td>
                <td align="right" class='awrc'>0.00</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>rdbms ipc message</td>
                <td align="right" class='awrnc'>28,572</td>
                <td align="right" class='awrnc'>99</td>
                <td align="right" class='awrnc'>71,989</td>
                <td align="right" class='awrnc'>2519.55ms</td>
                <td align="right" class='awrnc'>1,142.88</td>
                <td align="right" class='awrnc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>Space Manager: slave idle wait</td>
                <td align="right" class='awrc'>7,737</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>28,650</td>
                <td align="right" class='awrc'>3703.04ms</td>
                <td align="right" class='awrc'>309.48</td>
                <td align="right" class='awrc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>class slave wait</td>
                <td align="right" class='awrnc'>286</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>16,189</td>
                <td align="right" class='awrnc'>56.61 s</td>
                <td align="right" class='awrnc'>11.44</td>
                <td align="right" class='awrnc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>pmon timer</td>
                <td align="right" class='awrc'>2,130</td>
                <td align="right" class='awrc'>100</td>
                <td align="right" class='awrc'>7,164</td>
                <td align="right" class='awrc'>3363.44ms</td>
                <td align="right" class='awrc'>85.20</td>
                <td align="right" class='awrc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>DIAG idle wait</td>
                <td align="right" class='awrnc'>6,251</td>
                <td align="right" class='awrnc'>100</td>
                <td align="right" class='awrnc'>7,161</td>
                <td align="right" class='awrnc'>1145.53ms</td>
                <td align="right" class='awrnc'>250.04</td>
                <td align="right" class='awrnc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>smon timer</td>
                <td align="right" class='awrc'>14</td>
                <td align="right" class='awrc'>79</td>
                <td align="right" class='awrc'>3,681</td>
                <td align="right" class='awrc'>262.96 s</td>
                <td align="right" class='awrc'>0.56</td>
                <td align="right" class='awrc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>Streams AQ: qmn slave idle wait</td>
                <td align="right" class='awrnc'>121</td>
                <td align="right" class='awrnc'>2</td>
                <td align="right" class='awrnc'>3,674</td>
                <td align="right" class='awrnc'>30.37 s</td>
                <td align="right" class='awrnc'>4.84</td>
                <td align="right" class='awrnc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>Data Guard: Gap Manager</td>
                <td align="right" class='awrc'>56</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>3,639</td>
                <td align="right" class='awrc'>64.98 s</td>
                <td align="right" class='awrc'>2.24</td>
                <td align="right" class='awrc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>Data Guard: Timer</td>
                <td align="right" class='awrnc'>109</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>3,609</td>
                <td align="right" class='awrnc'>33.11 s</td>
                <td align="right" class='awrnc'>4.36</td>
                <td align="right" class='awrnc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>Streams AQ: qmn coordinator idle wait</td>
                <td align="right" class='awrc'>235</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" class='awrc'>3,586</td>
                <td align="right" class='awrc'>15.26 s</td>
                <td align="right" class='awrc'>9.40</td>
                <td align="right" class='awrc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>dispatcher timer</td>
                <td align="right" class='awrnc'>55</td>
                <td align="right" class='awrnc'>100</td>
                <td align="right" class='awrnc'>3,583</td>
                <td align="right" class='awrnc'>65.14 s</td>
                <td align="right" class='awrnc'>2.20</td>
                <td align="right" class='awrnc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>OFS idle</td>
                <td align="right" class='awrc'>1,065</td>
                <td align="right" class='awrc'>100</td>
                <td align="right" class='awrc'>3,582</td>
                <td align="right" class='awrc'>3363.51ms</td>
                <td align="right" class='awrc'>42.60</td>
                <td align="right" class='awrc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>pman timer</td>
                <td align="right" class='awrnc'>1,065</td>
                <td align="right" class='awrnc'>100</td>
                <td align="right" class='awrnc'>3,582</td>
                <td align="right" class='awrnc'>3363.43ms</td>
                <td align="right" class='awrnc'>42.60</td>
                <td align="right" class='awrnc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>AQPC idle</td>
                <td align="right" class='awrc'>108</td>
                <td align="right" class='awrc'>99</td>
                <td align="right" class='awrc'>3,582</td>
                <td align="right" class='awrc'>33.17 s</td>
                <td align="right" class='awrc'>4.32</td>
                <td align="right" class='awrc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>heartbeat redo informer</td>
                <td align="right" class='awrnc'>3,199</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>3,581</td>
                <td align="right" class='awrnc'>1119.51ms</td>
                <td align="right" class='awrnc'>127.96</td>
                <td align="right" class='awrnc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>wait for unread message on broadcast channel</td>
                <td align="right" class='awrc'>3,125</td>
                <td align="right" class='awrc'>100</td>
                <td align="right" class='awrc'>3,581</td>
                <td align="right" class='awrc'>1145.99ms</td>
                <td align="right" class='awrc'>125.00</td>
                <td align="right" class='awrc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>lreg timer</td>
                <td align="right" class='awrnc'>1,120</td>
                <td align="right" class='awrnc'>95</td>
                <td align="right" class='awrnc'>3,580</td>
                <td align="right" class='awrnc'>3196.25ms</td>
                <td align="right" class='awrnc'>44.80</td>
                <td align="right" class='awrnc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>jobq slave wait</td>
                <td align="right" class='awrc'>404</td>
                <td align="right" class='awrc'>98</td>
                <td align="right" class='awrc'>202</td>
                <td align="right" class='awrc'>498.87ms</td>
                <td align="right" class='awrc'>16.16</td>
                <td align="right" class='awrc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>SQL*Net message from client</td>
                <td align="right" class='awrnc'>3</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>3.85ms</td>
                <td align="right" class='awrnc'>0.12</td>
                <td align="right" class='awrnc'>&#160;</td>
            </tr>
        </table>
        <p/>
        <hr align="left" width="20%"/>
        <p/>
        <a class="awr" href="#21">Back to Wait Events Statistics</a>
        <br/>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <a class="awr" name="7400"></a>
        <h3 class="awr">Wait Event Histogram</h3>
        <ul>
            <li class="awr">Units for Total Waits column: K is 1000, M is 1000000, G is 1000000000 </li>
            <li class="awr">Units for % of Total Waits:     us is microseconds </li>
            <li class="awr">% of Total Waits: value of .0 indicates value was &lt;.05%;     value of null is truly 0 </li>
            <li class="awr">Ordered by Event (idle events last)</li>
        </ul>
        <table border="0" class="tdiff" summary="This table displays total number of waits, and information about total wait time, for each wait event">
            <tr>
                <td>&#160;</td>
                <td>&#160;</td>
                <th class="awrbg" colspan=" 8" id="%ofTotalWaits">% of Total Waits</th>
            </tr>
            <tr>
                <th class="awrbg" scope="col">Event</th>
                <th class="awrbg" scope="col">Total Waits</th>
                <th class="awrbg" scope="col" id="&lt;8us">&lt;8us</th>
                <th class="awrbg" scope="col" id="&lt;16us">&lt;16us</th>
                <th class="awrbg" scope="col" id="&lt;32us">&lt;32us</th>
                <th class="awrbg" scope="col" id="&lt;64us">&lt;64us</th>
                <th class="awrbg" scope="col" id="&lt;128us">&lt;128us</th>
                <th class="awrbg" scope="col" id="&lt;256us">&lt;256us</th>
                <th class="awrbg" scope="col" id="&lt;512us">&lt;512us</th>
                <th class="awrbg" scope="col" id="&gt;=512us">&gt;=512us</th>
            </tr>
            <tr>
                <td scope="row" class='awrc'>ADR block file read</td>
                <td align="right" class='awrc'>14</td>
                <td align="right" headers="%ofTotalWaits &lt;8us" class='awrclb'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;16us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;32us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;64us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;128us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;256us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &gt;=512us" class='awrcrb'>100.0</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>ADR block file write</td>
                <td align="right" class='awrnc'>3</td>
                <td align="right" headers="%ofTotalWaits &lt;8us" class='awrnclb'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;16us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;32us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;64us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;128us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;256us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &gt;=512us" class='awrncrb'>100.0</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>ADR file lock</td>
                <td align="right" class='awrc'>4</td>
                <td align="right" headers="%ofTotalWaits &lt;8us" class='awrclb'>50.0</td>
                <td align="right" headers="%ofTotalWaits &lt;16us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;32us" class='awrc'>25.0</td>
                <td align="right" headers="%ofTotalWaits &lt;64us" class='awrc'>25.0</td>
                <td align="right" headers="%ofTotalWaits &lt;128us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;256us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &gt;=512us" class='awrcrb'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>AQ Background Master: slave start</td>
                <td align="right" class='awrnc'>2</td>
                <td align="right" headers="%ofTotalWaits &lt;8us" class='awrnclb'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;16us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;32us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;64us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;128us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;256us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &gt;=512us" class='awrncrb'>100.0</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>AWR Flush</td>
                <td align="right" class='awrc'>2</td>
                <td align="right" headers="%ofTotalWaits &lt;8us" class='awrclb'>100.0</td>
                <td align="right" headers="%ofTotalWaits &lt;16us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;32us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;64us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;128us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;256us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &gt;=512us" class='awrcrb'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>Disk file operations I/O</td>
                <td align="right" class='awrnc'>64</td>
                <td align="right" headers="%ofTotalWaits &lt;8us" class='awrnclb'>14.1</td>
                <td align="right" headers="%ofTotalWaits &lt;16us" class='awrnc'>18.8</td>
                <td align="right" headers="%ofTotalWaits &lt;32us" class='awrnc'>17.2</td>
                <td align="right" headers="%ofTotalWaits &lt;64us" class='awrnc'>29.7</td>
                <td align="right" headers="%ofTotalWaits &lt;128us" class='awrnc'>14.1</td>
                <td align="right" headers="%ofTotalWaits &lt;256us" class='awrnc'>4.7</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrnc'>1.6</td>
                <td align="right" headers="%ofTotalWaits &gt;=512us" class='awrncrb'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>KSV master wait</td>
                <td align="right" class='awrc'>274</td>
                <td align="right" headers="%ofTotalWaits &lt;8us" class='awrclb'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;16us" class='awrc'>24.8</td>
                <td align="right" headers="%ofTotalWaits &lt;32us" class='awrc'>38.3</td>
                <td align="right" headers="%ofTotalWaits &lt;64us" class='awrc'>26.3</td>
                <td align="right" headers="%ofTotalWaits &lt;128us" class='awrc'>8.0</td>
                <td align="right" headers="%ofTotalWaits &lt;256us" class='awrc'>1.5</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrc'>.7</td>
                <td align="right" headers="%ofTotalWaits &gt;=512us" class='awrcrb'>.4</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>LGWR wait for redo copy</td>
                <td align="right" class='awrnc'>1</td>
                <td align="right" headers="%ofTotalWaits &lt;8us" class='awrnclb'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;16us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;32us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;64us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;128us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;256us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &gt;=512us" class='awrncrb'>100.0</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>PGA memory operation</td>
                <td align="right" class='awrc'>677</td>
                <td align="right" headers="%ofTotalWaits &lt;8us" class='awrclb'>60.0</td>
                <td align="right" headers="%ofTotalWaits &lt;16us" class='awrc'>29.1</td>
                <td align="right" headers="%ofTotalWaits &lt;32us" class='awrc'>8.9</td>
                <td align="right" headers="%ofTotalWaits &lt;64us" class='awrc'>1.6</td>
                <td align="right" headers="%ofTotalWaits &lt;128us" class='awrc'>.3</td>
                <td align="right" headers="%ofTotalWaits &lt;256us" class='awrc'>.1</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &gt;=512us" class='awrcrb'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>SQL*Net break/reset to client</td>
                <td align="right" class='awrnc'>12</td>
                <td align="right" headers="%ofTotalWaits &lt;8us" class='awrnclb'>50.0</td>
                <td align="right" headers="%ofTotalWaits &lt;16us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;32us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;64us" class='awrnc'>8.3</td>
                <td align="right" headers="%ofTotalWaits &lt;128us" class='awrnc'>33.3</td>
                <td align="right" headers="%ofTotalWaits &lt;256us" class='awrnc'>8.3</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &gt;=512us" class='awrncrb'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>SQL*Net message to client</td>
                <td align="right" class='awrc'>35</td>
                <td align="right" headers="%ofTotalWaits &lt;8us" class='awrclb'>94.3</td>
                <td align="right" headers="%ofTotalWaits &lt;16us" class='awrc'>5.7</td>
                <td align="right" headers="%ofTotalWaits &lt;32us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;64us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;128us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;256us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &gt;=512us" class='awrcrb'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>asynch descriptor resize</td>
                <td align="right" class='awrnc'>25</td>
                <td align="right" headers="%ofTotalWaits &lt;8us" class='awrnclb'>60.0</td>
                <td align="right" headers="%ofTotalWaits &lt;16us" class='awrnc'>36.0</td>
                <td align="right" headers="%ofTotalWaits &lt;32us" class='awrnc'>4.0</td>
                <td align="right" headers="%ofTotalWaits &lt;64us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;128us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;256us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &gt;=512us" class='awrncrb'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>buffer busy waits</td>
                <td align="right" class='awrc'>2</td>
                <td align="right" headers="%ofTotalWaits &lt;8us" class='awrclb'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;16us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;32us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;64us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;128us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;256us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &gt;=512us" class='awrcrb'>100.0</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>control file parallel write</td>
                <td align="right" class='awrnc'>1266</td>
                <td align="right" headers="%ofTotalWaits &lt;8us" class='awrnclb'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;16us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;32us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;64us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;128us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;256us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &gt;=512us" class='awrncrb'>100.0</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>control file sequential read</td>
                <td align="right" class='awrc'>7192</td>
                <td align="right" headers="%ofTotalWaits &lt;8us" class='awrclb'>76.2</td>
                <td align="right" headers="%ofTotalWaits &lt;16us" class='awrc'>15.6</td>
                <td align="right" headers="%ofTotalWaits &lt;32us" class='awrc'>7.1</td>
                <td align="right" headers="%ofTotalWaits &lt;64us" class='awrc'>.8</td>
                <td align="right" headers="%ofTotalWaits &lt;128us" class='awrc'>.2</td>
                <td align="right" headers="%ofTotalWaits &lt;256us" class='awrc'>.0</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrc'>.0</td>
                <td align="right" headers="%ofTotalWaits &gt;=512us" class='awrcrb'>.0</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>db file async I/O submit</td>
                <td align="right" class='awrnc'>651</td>
                <td align="right" headers="%ofTotalWaits &lt;8us" class='awrnclb'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;16us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;32us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;64us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;128us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;256us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &gt;=512us" class='awrncrb'>100.0</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>db file parallel read</td>
                <td align="right" class='awrc'>31</td>
                <td align="right" headers="%ofTotalWaits &lt;8us" class='awrclb'>3.2</td>
                <td align="right" headers="%ofTotalWaits &lt;16us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;32us" class='awrc'>12.9</td>
                <td align="right" headers="%ofTotalWaits &lt;64us" class='awrc'>12.9</td>
                <td align="right" headers="%ofTotalWaits &lt;128us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;256us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrc'>16.1</td>
                <td align="right" headers="%ofTotalWaits &gt;=512us" class='awrcrb'>54.8</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>db file scattered read</td>
                <td align="right" class='awrnc'>33</td>
                <td align="right" headers="%ofTotalWaits &lt;8us" class='awrnclb'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;16us" class='awrnc'>9.1</td>
                <td align="right" headers="%ofTotalWaits &lt;32us" class='awrnc'>24.2</td>
                <td align="right" headers="%ofTotalWaits &lt;64us" class='awrnc'>9.1</td>
                <td align="right" headers="%ofTotalWaits &lt;128us" class='awrnc'>9.1</td>
                <td align="right" headers="%ofTotalWaits &lt;256us" class='awrnc'>3.0</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrnc'>3.0</td>
                <td align="right" headers="%ofTotalWaits &gt;=512us" class='awrncrb'>42.4</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>db file sequential read</td>
                <td align="right" class='awrc'>290</td>
                <td align="right" headers="%ofTotalWaits &lt;8us" class='awrclb'>6.6</td>
                <td align="right" headers="%ofTotalWaits &lt;16us" class='awrc'>15.5</td>
                <td align="right" headers="%ofTotalWaits &lt;32us" class='awrc'>5.2</td>
                <td align="right" headers="%ofTotalWaits &lt;64us" class='awrc'>6.9</td>
                <td align="right" headers="%ofTotalWaits &lt;128us" class='awrc'>3.8</td>
                <td align="right" headers="%ofTotalWaits &lt;256us" class='awrc'>1.4</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrc'>.7</td>
                <td align="right" headers="%ofTotalWaits &gt;=512us" class='awrcrb'>60.0</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>direct path write</td>
                <td align="right" class='awrnc'>12</td>
                <td align="right" headers="%ofTotalWaits &lt;8us" class='awrnclb'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;16us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;32us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;64us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;128us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;256us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &gt;=512us" class='awrncrb'>100.0</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>enq: CR - block range reuse ckpt</td>
                <td align="right" class='awrc'>2</td>
                <td align="right" headers="%ofTotalWaits &lt;8us" class='awrclb'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;16us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;32us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;64us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;128us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;256us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &gt;=512us" class='awrcrb'>100.0</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>flashback log file read</td>
                <td align="right" class='awrnc'>4</td>
                <td align="right" headers="%ofTotalWaits &lt;8us" class='awrnclb'>100.0</td>
                <td align="right" headers="%ofTotalWaits &lt;16us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;32us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;64us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;128us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;256us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &gt;=512us" class='awrncrb'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>flashback log file sync</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" headers="%ofTotalWaits &lt;8us" class='awrclb'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;16us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;32us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;64us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;128us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;256us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &gt;=512us" class='awrcrb'>100.0</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>flashback log file write</td>
                <td align="right" class='awrnc'>58</td>
                <td align="right" headers="%ofTotalWaits &lt;8us" class='awrnclb'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;16us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;32us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;64us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;128us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;256us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &gt;=512us" class='awrncrb'>100.0</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>index (re)build lock or pin object</td>
                <td align="right" class='awrc'>5</td>
                <td align="right" headers="%ofTotalWaits &lt;8us" class='awrclb'>100.0</td>
                <td align="right" headers="%ofTotalWaits &lt;16us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;32us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;64us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;128us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;256us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &gt;=512us" class='awrcrb'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>latch free</td>
                <td align="right" class='awrnc'>25</td>
                <td align="right" headers="%ofTotalWaits &lt;8us" class='awrnclb'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;16us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;32us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;64us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;128us" class='awrnc'>8.0</td>
                <td align="right" headers="%ofTotalWaits &lt;256us" class='awrnc'>20.0</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrnc'>20.0</td>
                <td align="right" headers="%ofTotalWaits &gt;=512us" class='awrncrb'>52.0</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>latch: cache buffers chains</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" headers="%ofTotalWaits &lt;8us" class='awrclb'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;16us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;32us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;64us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;128us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;256us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &gt;=512us" class='awrcrb'>100.0</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>latch: cache buffers lru chain</td>
                <td align="right" class='awrnc'>3</td>
                <td align="right" headers="%ofTotalWaits &lt;8us" class='awrnclb'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;16us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;32us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;64us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;128us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;256us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &gt;=512us" class='awrncrb'>100.0</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>log file parallel write</td>
                <td align="right" class='awrc'>192</td>
                <td align="right" headers="%ofTotalWaits &lt;8us" class='awrclb'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;16us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;32us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;64us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;128us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;256us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &gt;=512us" class='awrcrb'>100.0</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>log file sync</td>
                <td align="right" class='awrnc'>25</td>
                <td align="right" headers="%ofTotalWaits &lt;8us" class='awrnclb'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;16us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;32us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;64us" class='awrnc'>4.0</td>
                <td align="right" headers="%ofTotalWaits &lt;128us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;256us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &gt;=512us" class='awrncrb'>96.0</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>oracle thread bootstrap</td>
                <td align="right" class='awrc'>30</td>
                <td align="right" headers="%ofTotalWaits &lt;8us" class='awrclb'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;16us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;32us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;64us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;128us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;256us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &gt;=512us" class='awrcrb'>100.0</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>os thread creation</td>
                <td align="right" class='awrnc'>30</td>
                <td align="right" headers="%ofTotalWaits &lt;8us" class='awrnclb'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;16us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;32us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;64us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;128us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;256us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &gt;=512us" class='awrncrb'>100.0</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>reliable message</td>
                <td align="right" class='awrc'>7</td>
                <td align="right" headers="%ofTotalWaits &lt;8us" class='awrclb'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;16us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;32us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;64us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;128us" class='awrc'>14.3</td>
                <td align="right" headers="%ofTotalWaits &lt;256us" class='awrc'>42.9</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &gt;=512us" class='awrcrb'>42.9</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>resmgr:cpu quantum</td>
                <td align="right" class='awrnc'>32</td>
                <td align="right" headers="%ofTotalWaits &lt;8us" class='awrnclb'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;16us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;32us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;64us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;128us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;256us" class='awrnc'>3.1</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrnc'>9.4</td>
                <td align="right" headers="%ofTotalWaits &gt;=512us" class='awrncrb'>87.5</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>AQPC idle</td>
                <td align="right" class='awrc'>108</td>
                <td align="right" headers="%ofTotalWaits &lt;8us" class='awrclb'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;16us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;32us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;64us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;128us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;256us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &gt;=512us" class='awrcrb'>100.0</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>DIAG idle wait</td>
                <td align="right" class='awrnc'>6251</td>
                <td align="right" headers="%ofTotalWaits &lt;8us" class='awrnclb'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;16us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;32us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;64us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;128us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;256us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &gt;=512us" class='awrncrb'>100.0</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>Data Guard: Gap Manager</td>
                <td align="right" class='awrc'>56</td>
                <td align="right" headers="%ofTotalWaits &lt;8us" class='awrclb'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;16us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;32us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;64us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;128us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;256us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &gt;=512us" class='awrcrb'>100.0</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>Data Guard: Timer</td>
                <td align="right" class='awrnc'>109</td>
                <td align="right" headers="%ofTotalWaits &lt;8us" class='awrnclb'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;16us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;32us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;64us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;128us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;256us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &gt;=512us" class='awrncrb'>100.0</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>OFS idle</td>
                <td align="right" class='awrc'>1065</td>
                <td align="right" headers="%ofTotalWaits &lt;8us" class='awrclb'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;16us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;32us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;64us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;128us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;256us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &gt;=512us" class='awrcrb'>100.0</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>SQL*Net message from client</td>
                <td align="right" class='awrnc'>35</td>
                <td align="right" headers="%ofTotalWaits &lt;8us" class='awrnclb'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;16us" class='awrnc'>2.9</td>
                <td align="right" headers="%ofTotalWaits &lt;32us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;64us" class='awrnc'>2.9</td>
                <td align="right" headers="%ofTotalWaits &lt;128us" class='awrnc'>11.4</td>
                <td align="right" headers="%ofTotalWaits &lt;256us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrnc'>5.7</td>
                <td align="right" headers="%ofTotalWaits &gt;=512us" class='awrncrb'>77.1</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>Space Manager: slave idle wait</td>
                <td align="right" class='awrc'>7737</td>
                <td align="right" headers="%ofTotalWaits &lt;8us" class='awrclb'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;16us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;32us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;64us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;128us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;256us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &gt;=512us" class='awrcrb'>100.0</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>Streams AQ: qmn coordinator idle wait</td>
                <td align="right" class='awrnc'>235</td>
                <td align="right" headers="%ofTotalWaits &lt;8us" class='awrnclb'>1.7</td>
                <td align="right" headers="%ofTotalWaits &lt;16us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;32us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;64us" class='awrnc'>21.3</td>
                <td align="right" headers="%ofTotalWaits &lt;128us" class='awrnc'>17.9</td>
                <td align="right" headers="%ofTotalWaits &lt;256us" class='awrnc'>4.3</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrnc'>1.7</td>
                <td align="right" headers="%ofTotalWaits &gt;=512us" class='awrncrb'>53.2</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>Streams AQ: qmn slave idle wait</td>
                <td align="right" class='awrc'>121</td>
                <td align="right" headers="%ofTotalWaits &lt;8us" class='awrclb'>3.3</td>
                <td align="right" headers="%ofTotalWaits &lt;16us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;32us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;64us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;128us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;256us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &gt;=512us" class='awrcrb'>96.7</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>class slave wait</td>
                <td align="right" class='awrnc'>288</td>
                <td align="right" headers="%ofTotalWaits &lt;8us" class='awrnclb'>.3</td>
                <td align="right" headers="%ofTotalWaits &lt;16us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;32us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;64us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;128us" class='awrnc'>.3</td>
                <td align="right" headers="%ofTotalWaits &lt;256us" class='awrnc'>1.4</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrnc'>.7</td>
                <td align="right" headers="%ofTotalWaits &gt;=512us" class='awrncrb'>97.2</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>dispatcher timer</td>
                <td align="right" class='awrc'>55</td>
                <td align="right" headers="%ofTotalWaits &lt;8us" class='awrclb'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;16us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;32us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;64us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;128us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;256us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &gt;=512us" class='awrcrb'>100.0</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>heartbeat redo informer</td>
                <td align="right" class='awrnc'>3198</td>
                <td align="right" headers="%ofTotalWaits &lt;8us" class='awrnclb'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;16us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;32us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;64us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;128us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;256us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &gt;=512us" class='awrncrb'>100.0</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>jobq slave wait</td>
                <td align="right" class='awrc'>404</td>
                <td align="right" headers="%ofTotalWaits &lt;8us" class='awrclb'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;16us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;32us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;64us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;128us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;256us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &gt;=512us" class='awrcrb'>100.0</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>lreg timer</td>
                <td align="right" class='awrnc'>1120</td>
                <td align="right" headers="%ofTotalWaits &lt;8us" class='awrnclb'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;16us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;32us" class='awrnc'>3.6</td>
                <td align="right" headers="%ofTotalWaits &lt;64us" class='awrnc'>1.0</td>
                <td align="right" headers="%ofTotalWaits &lt;128us" class='awrnc'>.1</td>
                <td align="right" headers="%ofTotalWaits &lt;256us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &gt;=512us" class='awrncrb'>95.4</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>pman timer</td>
                <td align="right" class='awrc'>1065</td>
                <td align="right" headers="%ofTotalWaits &lt;8us" class='awrclb'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;16us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;32us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;64us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;128us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;256us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &gt;=512us" class='awrcrb'>100.0</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>pmon timer</td>
                <td align="right" class='awrnc'>2130</td>
                <td align="right" headers="%ofTotalWaits &lt;8us" class='awrnclb'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;16us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;32us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;64us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;128us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;256us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &gt;=512us" class='awrncrb'>100.0</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>rdbms ipc message</td>
                <td align="right" class='awrc'>28.6K</td>
                <td align="right" headers="%ofTotalWaits &lt;8us" class='awrclb'>.1</td>
                <td align="right" headers="%ofTotalWaits &lt;16us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;32us" class='awrc'>.0</td>
                <td align="right" headers="%ofTotalWaits &lt;64us" class='awrc'>.0</td>
                <td align="right" headers="%ofTotalWaits &lt;128us" class='awrc'>.0</td>
                <td align="right" headers="%ofTotalWaits &lt;256us" class='awrc'>.0</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrc'>.0</td>
                <td align="right" headers="%ofTotalWaits &gt;=512us" class='awrcrb'>99.8</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>smon timer</td>
                <td align="right" class='awrnc'>14</td>
                <td align="right" headers="%ofTotalWaits &lt;8us" class='awrnclb'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;16us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;32us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;64us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;128us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;256us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &gt;=512us" class='awrncrb'>100.0</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>wait for unread message on broadcast channel</td>
                <td align="right" class='awrc'>3125</td>
                <td align="right" headers="%ofTotalWaits &lt;8us" class='awrclb'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;16us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;32us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;64us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;128us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;256us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &gt;=512us" class='awrcrb'>100.0</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>watchdog main loop</td>
                <td align="right" class='awrnc'>2130</td>
                <td align="right" headers="%ofTotalWaits &lt;8us" class='awrnclb'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;16us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;32us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;64us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;128us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;256us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &gt;=512us" class='awrncrb'>100.0</td>
            </tr>
        </table>
        <p/>
        <hr align="left" width="20%"/>
        <p/>
        <a class="awr" href="#21">Back to Wait Events Statistics</a>
        <br/>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <a class="awr" name="7405"></a>
        <h3 class="awr">Wait Event Histogram (up to 64 us)</h3>
        <ul>
            <li class="awr">Units for Total Waits column: K is 1000, M is 1000000, G is 1000000000 </li>
            <li class="awr">Units for % of Total Waits:     us is microseconds  </li>
            <li class="awr">% of Total Waits: total waits for all wait classes, including Idle </li>
            <li class="awr">% of Total Waits: value of .0 indicates value was &lt;.05%;     value of null is truly 0 </li>
            <li class="awr">Ordered by Event (only non-idle events are displayed)</li>
        </ul>
        <table border="0" class="tdiff" summary="This table displays total number of waits, and information about total wait time, for each wait event">
            <tr>
                <td>&#160;</td>
                <td>&#160;</td>
                <th class="awrbg" colspan=" 8" id="%ofTotalWaits">% of Total Waits</th>
            </tr>
            <tr>
                <th class="awrbg" scope="col">Event</th>
                <th class="awrbg" scope="col">Waits 1us  - 64us</th>
                <th class="awrbg" scope="col" id="&lt;1us">&lt;1us</th>
                <th class="awrbg" scope="col" id="&lt;2us">&lt;2us</th>
                <th class="awrbg" scope="col" id="&lt;4us">&lt;4us</th>
                <th class="awrbg" scope="col" id="&lt;8us">&lt;8us</th>
                <th class="awrbg" scope="col" id="&lt;16us">&lt;16us</th>
                <th class="awrbg" scope="col" id="&lt;32us">&lt;32us</th>
                <th class="awrbg" scope="col" id="&lt;64us">&lt;64us</th>
                <th class="awrbg" scope="col" id="&gt;=64us">&gt;=64us</th>
            </tr>
            <tr>
                <td scope="row" class='awrc'>ADR file lock</td>
                <td align="right" class='awrc'>4</td>
                <td align="right" headers="%ofTotalWaits &lt;1us" class='awrclb'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;2us" class='awrc'>25.0</td>
                <td align="right" headers="%ofTotalWaits &lt;4us" class='awrc'>25.0</td>
                <td align="right" headers="%ofTotalWaits &lt;8us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;16us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;32us" class='awrc'>25.0</td>
                <td align="right" headers="%ofTotalWaits &lt;64us" class='awrc'>25.0</td>
                <td align="right" headers="%ofTotalWaits &gt;=64us" class='awrcrb'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>AWR Flush</td>
                <td align="right" class='awrnc'>2</td>
                <td align="right" headers="%ofTotalWaits &lt;1us" class='awrnclb'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;2us" class='awrnc'>50.0</td>
                <td align="right" headers="%ofTotalWaits &lt;4us" class='awrnc'>50.0</td>
                <td align="right" headers="%ofTotalWaits &lt;8us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;16us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;32us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;64us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &gt;=64us" class='awrncrb'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>Disk file operations I/O</td>
                <td align="right" class='awrc'>51</td>
                <td align="right" headers="%ofTotalWaits &lt;1us" class='awrclb'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;2us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;4us" class='awrc'>1.6</td>
                <td align="right" headers="%ofTotalWaits &lt;8us" class='awrc'>12.5</td>
                <td align="right" headers="%ofTotalWaits &lt;16us" class='awrc'>18.8</td>
                <td align="right" headers="%ofTotalWaits &lt;32us" class='awrc'>17.2</td>
                <td align="right" headers="%ofTotalWaits &lt;64us" class='awrc'>29.7</td>
                <td align="right" headers="%ofTotalWaits &gt;=64us" class='awrcrb'>20.3</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>KSV master wait</td>
                <td align="right" class='awrnc'>245</td>
                <td align="right" headers="%ofTotalWaits &lt;1us" class='awrnclb'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;2us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;4us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;8us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;16us" class='awrnc'>24.8</td>
                <td align="right" headers="%ofTotalWaits &lt;32us" class='awrnc'>38.3</td>
                <td align="right" headers="%ofTotalWaits &lt;64us" class='awrnc'>26.3</td>
                <td align="right" headers="%ofTotalWaits &gt;=64us" class='awrncrb'>10.6</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>PGA memory operation</td>
                <td align="right" class='awrc'>674</td>
                <td align="right" headers="%ofTotalWaits &lt;1us" class='awrclb'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;2us" class='awrc'>.9</td>
                <td align="right" headers="%ofTotalWaits &lt;4us" class='awrc'>26.4</td>
                <td align="right" headers="%ofTotalWaits &lt;8us" class='awrc'>32.6</td>
                <td align="right" headers="%ofTotalWaits &lt;16us" class='awrc'>29.1</td>
                <td align="right" headers="%ofTotalWaits &lt;32us" class='awrc'>8.9</td>
                <td align="right" headers="%ofTotalWaits &lt;64us" class='awrc'>1.6</td>
                <td align="right" headers="%ofTotalWaits &gt;=64us" class='awrcrb'>.4</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>SQL*Net break/reset to client</td>
                <td align="right" class='awrnc'>7</td>
                <td align="right" headers="%ofTotalWaits &lt;1us" class='awrnclb'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;2us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;4us" class='awrnc'>25.0</td>
                <td align="right" headers="%ofTotalWaits &lt;8us" class='awrnc'>25.0</td>
                <td align="right" headers="%ofTotalWaits &lt;16us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;32us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;64us" class='awrnc'>8.3</td>
                <td align="right" headers="%ofTotalWaits &gt;=64us" class='awrncrb'>41.7</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>SQL*Net message to client</td>
                <td align="right" class='awrc'>35</td>
                <td align="right" headers="%ofTotalWaits &lt;1us" class='awrclb'>8.6</td>
                <td align="right" headers="%ofTotalWaits &lt;2us" class='awrc'>37.1</td>
                <td align="right" headers="%ofTotalWaits &lt;4us" class='awrc'>34.3</td>
                <td align="right" headers="%ofTotalWaits &lt;8us" class='awrc'>14.3</td>
                <td align="right" headers="%ofTotalWaits &lt;16us" class='awrc'>5.7</td>
                <td align="right" headers="%ofTotalWaits &lt;32us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;64us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &gt;=64us" class='awrcrb'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>asynch descriptor resize</td>
                <td align="right" class='awrnc'>25</td>
                <td align="right" headers="%ofTotalWaits &lt;1us" class='awrnclb'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;2us" class='awrnc'>20.0</td>
                <td align="right" headers="%ofTotalWaits &lt;4us" class='awrnc'>20.0</td>
                <td align="right" headers="%ofTotalWaits &lt;8us" class='awrnc'>20.0</td>
                <td align="right" headers="%ofTotalWaits &lt;16us" class='awrnc'>36.0</td>
                <td align="right" headers="%ofTotalWaits &lt;32us" class='awrnc'>4.0</td>
                <td align="right" headers="%ofTotalWaits &lt;64us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &gt;=64us" class='awrncrb'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>control file sequential read</td>
                <td align="right" class='awrc'>7172</td>
                <td align="right" headers="%ofTotalWaits &lt;1us" class='awrclb'>.0</td>
                <td align="right" headers="%ofTotalWaits &lt;2us" class='awrc'>1.9</td>
                <td align="right" headers="%ofTotalWaits &lt;4us" class='awrc'>53.5</td>
                <td align="right" headers="%ofTotalWaits &lt;8us" class='awrc'>20.8</td>
                <td align="right" headers="%ofTotalWaits &lt;16us" class='awrc'>15.6</td>
                <td align="right" headers="%ofTotalWaits &lt;32us" class='awrc'>7.1</td>
                <td align="right" headers="%ofTotalWaits &lt;64us" class='awrc'>.8</td>
                <td align="right" headers="%ofTotalWaits &gt;=64us" class='awrcrb'>.3</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>db file parallel read</td>
                <td align="right" class='awrnc'>9</td>
                <td align="right" headers="%ofTotalWaits &lt;1us" class='awrnclb'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;2us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;4us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;8us" class='awrnc'>3.2</td>
                <td align="right" headers="%ofTotalWaits &lt;16us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;32us" class='awrnc'>12.9</td>
                <td align="right" headers="%ofTotalWaits &lt;64us" class='awrnc'>12.9</td>
                <td align="right" headers="%ofTotalWaits &gt;=64us" class='awrncrb'>71.0</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>db file scattered read</td>
                <td align="right" class='awrc'>14</td>
                <td align="right" headers="%ofTotalWaits &lt;1us" class='awrclb'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;2us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;4us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;8us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;16us" class='awrc'>9.1</td>
                <td align="right" headers="%ofTotalWaits &lt;32us" class='awrc'>24.2</td>
                <td align="right" headers="%ofTotalWaits &lt;64us" class='awrc'>9.1</td>
                <td align="right" headers="%ofTotalWaits &gt;=64us" class='awrcrb'>57.6</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>db file sequential read</td>
                <td align="right" class='awrnc'>99</td>
                <td align="right" headers="%ofTotalWaits &lt;1us" class='awrnclb'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;2us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;4us" class='awrnc'>1.4</td>
                <td align="right" headers="%ofTotalWaits &lt;8us" class='awrnc'>5.2</td>
                <td align="right" headers="%ofTotalWaits &lt;16us" class='awrnc'>15.5</td>
                <td align="right" headers="%ofTotalWaits &lt;32us" class='awrnc'>5.2</td>
                <td align="right" headers="%ofTotalWaits &lt;64us" class='awrnc'>6.9</td>
                <td align="right" headers="%ofTotalWaits &gt;=64us" class='awrncrb'>65.9</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>flashback log file read</td>
                <td align="right" class='awrc'>4</td>
                <td align="right" headers="%ofTotalWaits &lt;1us" class='awrclb'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;2us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;4us" class='awrc'>75.0</td>
                <td align="right" headers="%ofTotalWaits &lt;8us" class='awrc'>25.0</td>
                <td align="right" headers="%ofTotalWaits &lt;16us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;32us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;64us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &gt;=64us" class='awrcrb'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>index (re)build lock or pin object</td>
                <td align="right" class='awrnc'>5</td>
                <td align="right" headers="%ofTotalWaits &lt;1us" class='awrnclb'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;2us" class='awrnc'>20.0</td>
                <td align="right" headers="%ofTotalWaits &lt;4us" class='awrnc'>60.0</td>
                <td align="right" headers="%ofTotalWaits &lt;8us" class='awrnc'>20.0</td>
                <td align="right" headers="%ofTotalWaits &lt;16us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;32us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;64us" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &gt;=64us" class='awrncrb'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>log file sync</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" headers="%ofTotalWaits &lt;1us" class='awrclb'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;2us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;4us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;8us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;16us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;32us" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;64us" class='awrc'>4.0</td>
                <td align="right" headers="%ofTotalWaits &gt;=64us" class='awrcrb'>96.0</td>
            </tr>
        </table>
        <p/>
        <hr align="left" width="20%"/>
        <p/>
        <a class="awr" href="#21">Back to Wait Events Statistics</a>
        <br/>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <a class="awr" name="7410"></a>
        <h3 class="awr">Wait Event Histogram (up to 32 ms)</h3>
        <ul>
            <li class="awr">Units for Total Waits column: K is 1000, M is 1000000, G is 1000000000 </li>
            <li class="awr">Units for % of Total Waits:     us is microseconds,    ms is 1024 microseconds (approximately 1 millisecond) </li>
            <li class="awr">% of Total Waits: total waits for all wait classes, including Idle </li>
            <li class="awr">% of Total Waits: value of .0 indicates value was &lt;.05%;     value of null is truly 0 </li>
            <li class="awr">Ordered by Event (only non-idle events are displayed)</li>
        </ul>
        <table border="0" class="tdiff" summary="This table displays total number of waits, and information about total wait time, for each wait event">
            <tr>
                <td>&#160;</td>
                <td>&#160;</td>
                <th class="awrbg" colspan=" 8" id="%ofTotalWaits">% of Total Waits</th>
            </tr>
            <tr>
                <th class="awrbg" scope="col">Event</th>
                <th class="awrbg" scope="col">Waits 1ms  to 32ms</th>
                <th class="awrbg" scope="col" id="&lt;512us">&lt;512us</th>
                <th class="awrbg" scope="col" id="&lt;1ms">&lt;1ms</th>
                <th class="awrbg" scope="col" id="&lt;2ms">&lt;2ms</th>
                <th class="awrbg" scope="col" id="&lt;4ms">&lt;4ms</th>
                <th class="awrbg" scope="col" id="&lt;8ms">&lt;8ms</th>
                <th class="awrbg" scope="col" id="&lt;16ms">&lt;16ms</th>
                <th class="awrbg" scope="col" id="&lt;32ms">&lt;32ms</th>
                <th class="awrbg" scope="col" id="&gt;=32ms">&gt;=32ms</th>
            </tr>
            <tr>
                <td scope="row" class='awrc'>ADR block file read</td>
                <td align="right" class='awrc'>14</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrclb'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;1ms" class='awrc'>35.7</td>
                <td align="right" headers="%ofTotalWaits &lt;2ms" class='awrc'>35.7</td>
                <td align="right" headers="%ofTotalWaits &lt;4ms" class='awrc'>14.3</td>
                <td align="right" headers="%ofTotalWaits &lt;8ms" class='awrc'>14.3</td>
                <td align="right" headers="%ofTotalWaits &lt;16ms" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;32ms" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &gt;=32ms" class='awrcrb'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>ADR block file write</td>
                <td align="right" class='awrnc'>3</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrnclb'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;1ms" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;2ms" class='awrnc'>66.7</td>
                <td align="right" headers="%ofTotalWaits &lt;4ms" class='awrnc'>33.3</td>
                <td align="right" headers="%ofTotalWaits &lt;8ms" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;16ms" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;32ms" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &gt;=32ms" class='awrncrb'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>AQ Background Master: slave start</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrclb'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;1ms" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;2ms" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;4ms" class='awrc'>50.0</td>
                <td align="right" headers="%ofTotalWaits &lt;8ms" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;16ms" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;32ms" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &gt;=32ms" class='awrcrb'>50.0</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>KSV master wait</td>
                <td align="right" class='awrnc'>1</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrnclb'>99.6</td>
                <td align="right" headers="%ofTotalWaits &lt;1ms" class='awrnc'>.4</td>
                <td align="right" headers="%ofTotalWaits &lt;2ms" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;4ms" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;8ms" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;16ms" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;32ms" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &gt;=32ms" class='awrncrb'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>LGWR wait for redo copy</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrclb'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;1ms" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;2ms" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;4ms" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;8ms" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;16ms" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;32ms" class='awrc'>100.0</td>
                <td align="right" headers="%ofTotalWaits &gt;=32ms" class='awrcrb'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>buffer busy waits</td>
                <td align="right" class='awrnc'>2</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrnclb'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;1ms" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;2ms" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;4ms" class='awrnc'>100.0</td>
                <td align="right" headers="%ofTotalWaits &lt;8ms" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;16ms" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;32ms" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &gt;=32ms" class='awrncrb'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>control file parallel write</td>
                <td align="right" class='awrc'>1252</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrclb'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;1ms" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;2ms" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;4ms" class='awrc'>3.8</td>
                <td align="right" headers="%ofTotalWaits &lt;8ms" class='awrc'>27.0</td>
                <td align="right" headers="%ofTotalWaits &lt;16ms" class='awrc'>19.7</td>
                <td align="right" headers="%ofTotalWaits &lt;32ms" class='awrc'>48.4</td>
                <td align="right" headers="%ofTotalWaits &gt;=32ms" class='awrcrb'>1.1</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>control file sequential read</td>
                <td align="right" class='awrnc'>2</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrnclb'>100.0</td>
                <td align="right" headers="%ofTotalWaits &lt;1ms" class='awrnc'>.0</td>
                <td align="right" headers="%ofTotalWaits &lt;2ms" class='awrnc'>.0</td>
                <td align="right" headers="%ofTotalWaits &lt;4ms" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;8ms" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;16ms" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;32ms" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &gt;=32ms" class='awrncrb'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>db file async I/O submit</td>
                <td align="right" class='awrc'>648</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrclb'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;1ms" class='awrc'>.6</td>
                <td align="right" headers="%ofTotalWaits &lt;2ms" class='awrc'>6.0</td>
                <td align="right" headers="%ofTotalWaits &lt;4ms" class='awrc'>81.1</td>
                <td align="right" headers="%ofTotalWaits &lt;8ms" class='awrc'>8.8</td>
                <td align="right" headers="%ofTotalWaits &lt;16ms" class='awrc'>.5</td>
                <td align="right" headers="%ofTotalWaits &lt;32ms" class='awrc'>2.6</td>
                <td align="right" headers="%ofTotalWaits &gt;=32ms" class='awrcrb'>.5</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>db file parallel read</td>
                <td align="right" class='awrnc'>17</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrnclb'>45.2</td>
                <td align="right" headers="%ofTotalWaits &lt;1ms" class='awrnc'>12.9</td>
                <td align="right" headers="%ofTotalWaits &lt;2ms" class='awrnc'>16.1</td>
                <td align="right" headers="%ofTotalWaits &lt;4ms" class='awrnc'>19.4</td>
                <td align="right" headers="%ofTotalWaits &lt;8ms" class='awrnc'>6.5</td>
                <td align="right" headers="%ofTotalWaits &lt;16ms" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;32ms" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &gt;=32ms" class='awrncrb'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>db file scattered read</td>
                <td align="right" class='awrc'>14</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrclb'>57.6</td>
                <td align="right" headers="%ofTotalWaits &lt;1ms" class='awrc'>9.1</td>
                <td align="right" headers="%ofTotalWaits &lt;2ms" class='awrc'>12.1</td>
                <td align="right" headers="%ofTotalWaits &lt;4ms" class='awrc'>6.1</td>
                <td align="right" headers="%ofTotalWaits &lt;8ms" class='awrc'>12.1</td>
                <td align="right" headers="%ofTotalWaits &lt;16ms" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;32ms" class='awrc'>3.0</td>
                <td align="right" headers="%ofTotalWaits &gt;=32ms" class='awrcrb'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>db file sequential read</td>
                <td align="right" class='awrnc'>174</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrnclb'>40.0</td>
                <td align="right" headers="%ofTotalWaits &lt;1ms" class='awrnc'>26.2</td>
                <td align="right" headers="%ofTotalWaits &lt;2ms" class='awrnc'>22.8</td>
                <td align="right" headers="%ofTotalWaits &lt;4ms" class='awrnc'>7.9</td>
                <td align="right" headers="%ofTotalWaits &lt;8ms" class='awrnc'>2.1</td>
                <td align="right" headers="%ofTotalWaits &lt;16ms" class='awrnc'>.3</td>
                <td align="right" headers="%ofTotalWaits &lt;32ms" class='awrnc'>.7</td>
                <td align="right" headers="%ofTotalWaits &gt;=32ms" class='awrncrb'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>direct path write</td>
                <td align="right" class='awrc'>12</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrclb'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;1ms" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;2ms" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;4ms" class='awrc'>58.3</td>
                <td align="right" headers="%ofTotalWaits &lt;8ms" class='awrc'>41.7</td>
                <td align="right" headers="%ofTotalWaits &lt;16ms" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;32ms" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &gt;=32ms" class='awrcrb'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>enq: CR - block range reuse ckpt</td>
                <td align="right" class='awrnc'>2</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrnclb'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;1ms" class='awrnc'>100.0</td>
                <td align="right" headers="%ofTotalWaits &lt;2ms" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;4ms" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;8ms" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;16ms" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;32ms" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &gt;=32ms" class='awrncrb'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>flashback log file sync</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrclb'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;1ms" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;2ms" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;4ms" class='awrc'>100.0</td>
                <td align="right" headers="%ofTotalWaits &lt;8ms" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;16ms" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;32ms" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &gt;=32ms" class='awrcrb'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>flashback log file write</td>
                <td align="right" class='awrnc'>57</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrnclb'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;1ms" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;2ms" class='awrnc'>3.4</td>
                <td align="right" headers="%ofTotalWaits &lt;4ms" class='awrnc'>25.9</td>
                <td align="right" headers="%ofTotalWaits &lt;8ms" class='awrnc'>41.4</td>
                <td align="right" headers="%ofTotalWaits &lt;16ms" class='awrnc'>5.2</td>
                <td align="right" headers="%ofTotalWaits &lt;32ms" class='awrnc'>22.4</td>
                <td align="right" headers="%ofTotalWaits &gt;=32ms" class='awrncrb'>1.7</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>latch free</td>
                <td align="right" class='awrc'>13</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrclb'>48.0</td>
                <td align="right" headers="%ofTotalWaits &lt;1ms" class='awrc'>44.0</td>
                <td align="right" headers="%ofTotalWaits &lt;2ms" class='awrc'>8.0</td>
                <td align="right" headers="%ofTotalWaits &lt;4ms" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;8ms" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;16ms" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;32ms" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &gt;=32ms" class='awrcrb'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>latch: cache buffers chains</td>
                <td align="right" class='awrnc'>1</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrnclb'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;1ms" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;2ms" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;4ms" class='awrnc'>100.0</td>
                <td align="right" headers="%ofTotalWaits &lt;8ms" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;16ms" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;32ms" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &gt;=32ms" class='awrncrb'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>latch: cache buffers lru chain</td>
                <td align="right" class='awrc'>3</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrclb'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;1ms" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;2ms" class='awrc'>33.3</td>
                <td align="right" headers="%ofTotalWaits &lt;4ms" class='awrc'>66.7</td>
                <td align="right" headers="%ofTotalWaits &lt;8ms" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;16ms" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;32ms" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &gt;=32ms" class='awrcrb'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>log file parallel write</td>
                <td align="right" class='awrnc'>192</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrnclb'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;1ms" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;2ms" class='awrnc'>3.6</td>
                <td align="right" headers="%ofTotalWaits &lt;4ms" class='awrnc'>33.3</td>
                <td align="right" headers="%ofTotalWaits &lt;8ms" class='awrnc'>38.5</td>
                <td align="right" headers="%ofTotalWaits &lt;16ms" class='awrnc'>10.4</td>
                <td align="right" headers="%ofTotalWaits &lt;32ms" class='awrnc'>14.1</td>
                <td align="right" headers="%ofTotalWaits &gt;=32ms" class='awrncrb'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>log file sync</td>
                <td align="right" class='awrc'>23</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrclb'>4.0</td>
                <td align="right" headers="%ofTotalWaits &lt;1ms" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;2ms" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;4ms" class='awrc'>32.0</td>
                <td align="right" headers="%ofTotalWaits &lt;8ms" class='awrc'>20.0</td>
                <td align="right" headers="%ofTotalWaits &lt;16ms" class='awrc'>20.0</td>
                <td align="right" headers="%ofTotalWaits &lt;32ms" class='awrc'>20.0</td>
                <td align="right" headers="%ofTotalWaits &gt;=32ms" class='awrcrb'>4.0</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>oracle thread bootstrap</td>
                <td align="right" class='awrnc'>18</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrnclb'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;1ms" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;2ms" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;4ms" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;8ms" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;16ms" class='awrnc'>26.7</td>
                <td align="right" headers="%ofTotalWaits &lt;32ms" class='awrnc'>33.3</td>
                <td align="right" headers="%ofTotalWaits &gt;=32ms" class='awrncrb'>40.0</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>os thread creation</td>
                <td align="right" class='awrc'>25</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrclb'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;1ms" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;2ms" class='awrc'>10.0</td>
                <td align="right" headers="%ofTotalWaits &lt;4ms" class='awrc'>26.7</td>
                <td align="right" headers="%ofTotalWaits &lt;8ms" class='awrc'>13.3</td>
                <td align="right" headers="%ofTotalWaits &lt;16ms" class='awrc'>23.3</td>
                <td align="right" headers="%ofTotalWaits &lt;32ms" class='awrc'>10.0</td>
                <td align="right" headers="%ofTotalWaits &gt;=32ms" class='awrcrb'>16.7</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>reliable message</td>
                <td align="right" class='awrnc'>3</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrnclb'>57.1</td>
                <td align="right" headers="%ofTotalWaits &lt;1ms" class='awrnc'>14.3</td>
                <td align="right" headers="%ofTotalWaits &lt;2ms" class='awrnc'>28.6</td>
                <td align="right" headers="%ofTotalWaits &lt;4ms" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;8ms" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;16ms" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;32ms" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &gt;=32ms" class='awrncrb'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>resmgr:cpu quantum</td>
                <td align="right" class='awrc'>19</td>
                <td align="right" headers="%ofTotalWaits &lt;512us" class='awrclb'>12.5</td>
                <td align="right" headers="%ofTotalWaits &lt;1ms" class='awrc'>28.1</td>
                <td align="right" headers="%ofTotalWaits &lt;2ms" class='awrc'>9.4</td>
                <td align="right" headers="%ofTotalWaits &lt;4ms" class='awrc'>9.4</td>
                <td align="right" headers="%ofTotalWaits &lt;8ms" class='awrc'>3.1</td>
                <td align="right" headers="%ofTotalWaits &lt;16ms" class='awrc'>3.1</td>
                <td align="right" headers="%ofTotalWaits &lt;32ms" class='awrc'>6.3</td>
                <td align="right" headers="%ofTotalWaits &gt;=32ms" class='awrcrb'>28.1</td>
            </tr>
        </table>
        <p/>
        <hr align="left" width="20%"/>
        <p/>
        <a class="awr" href="#21">Back to Wait Events Statistics</a>
        <br/>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <a class="awr" name="7420"></a>
        <h3 class="awr">Wait Event Histogram (up to 2 sec)</h3>
        <ul>
            <li class="awr">Units for Total Waits column: K is 1000, M is 1000000, G is 1000000000 </li>
            <li class="awr">Units for % of Total Waits:     ms is milliseconds    s is 1024 milliseconds (approximately 1 second) </li>
            <li class="awr">% of Total Waits: total waits for all wait classes, including Idle </li>
            <li class="awr">% of Total Waits: value of .0 indicates value was &lt;.05%;     value of null is truly 0 </li>
            <li class="awr">Ordered by Event (only non-idle events are displayed)</li>
        </ul>
        <table border="0" class="tdiff" summary="This table displays total number of waits, and information about total wait time, for each wait event">
            <tr>
                <td>&#160;</td>
                <td>&#160;</td>
                <th class="awrbg" colspan=" 8" id="%ofTotalWaits">% of Total Waits</th>
            </tr>
            <tr>
                <th class="awrbg" scope="col">Event</th>
                <th class="awrbg" scope="col">Waits 64ms  to 2s</th>
                <th class="awrbg" scope="col" id="&lt;32ms">&lt;32ms</th>
                <th class="awrbg" scope="col" id="&lt;64ms">&lt;64ms</th>
                <th class="awrbg" scope="col" id="&lt;1/8s">&lt;1/8s</th>
                <th class="awrbg" scope="col" id="&lt;1/4s">&lt;1/4s</th>
                <th class="awrbg" scope="col" id="&lt;1/2s">&lt;1/2s</th>
                <th class="awrbg" scope="col" id="&lt;1s">&lt;1s</th>
                <th class="awrbg" scope="col" id="&lt;2s">&lt;2s</th>
                <th class="awrbg" scope="col" id="&gt;=2s">&gt;=2s</th>
            </tr>
            <tr>
                <td scope="row" class='awrc'>AQ Background Master: slave start</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" headers="%ofTotalWaits &lt;32ms" class='awrclb'>50.0</td>
                <td align="right" headers="%ofTotalWaits &lt;64ms" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;1/8s" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;1/4s" class='awrc'>50.0</td>
                <td align="right" headers="%ofTotalWaits &lt;1/2s" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;1s" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;2s" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &gt;=2s" class='awrcrb'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>control file parallel write</td>
                <td align="right" class='awrnc'>14</td>
                <td align="right" headers="%ofTotalWaits &lt;32ms" class='awrnclb'>98.9</td>
                <td align="right" headers="%ofTotalWaits &lt;64ms" class='awrnc'>.6</td>
                <td align="right" headers="%ofTotalWaits &lt;1/8s" class='awrnc'>.1</td>
                <td align="right" headers="%ofTotalWaits &lt;1/4s" class='awrnc'>.1</td>
                <td align="right" headers="%ofTotalWaits &lt;1/2s" class='awrnc'>.4</td>
                <td align="right" headers="%ofTotalWaits &lt;1s" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;2s" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &gt;=2s" class='awrncrb'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>db file async I/O submit</td>
                <td align="right" class='awrc'>3</td>
                <td align="right" headers="%ofTotalWaits &lt;32ms" class='awrclb'>99.5</td>
                <td align="right" headers="%ofTotalWaits &lt;64ms" class='awrc'>.2</td>
                <td align="right" headers="%ofTotalWaits &lt;1/8s" class='awrc'>.3</td>
                <td align="right" headers="%ofTotalWaits &lt;1/4s" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;1/2s" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;1s" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;2s" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &gt;=2s" class='awrcrb'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>flashback log file write</td>
                <td align="right" class='awrnc'>1</td>
                <td align="right" headers="%ofTotalWaits &lt;32ms" class='awrnclb'>98.3</td>
                <td align="right" headers="%ofTotalWaits &lt;64ms" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;1/8s" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;1/4s" class='awrnc'>1.7</td>
                <td align="right" headers="%ofTotalWaits &lt;1/2s" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;1s" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;2s" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &gt;=2s" class='awrncrb'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>log file sync</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" headers="%ofTotalWaits &lt;32ms" class='awrclb'>96.0</td>
                <td align="right" headers="%ofTotalWaits &lt;64ms" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;1/8s" class='awrc'>4.0</td>
                <td align="right" headers="%ofTotalWaits &lt;1/4s" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;1/2s" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;1s" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;2s" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &gt;=2s" class='awrcrb'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>oracle thread bootstrap</td>
                <td align="right" class='awrnc'>12</td>
                <td align="right" headers="%ofTotalWaits &lt;32ms" class='awrnclb'>60.0</td>
                <td align="right" headers="%ofTotalWaits &lt;64ms" class='awrnc'>20.0</td>
                <td align="right" headers="%ofTotalWaits &lt;1/8s" class='awrnc'>3.3</td>
                <td align="right" headers="%ofTotalWaits &lt;1/4s" class='awrnc'>3.3</td>
                <td align="right" headers="%ofTotalWaits &lt;1/2s" class='awrnc'>6.7</td>
                <td align="right" headers="%ofTotalWaits &lt;1s" class='awrnc'>6.7</td>
                <td align="right" headers="%ofTotalWaits &lt;2s" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &gt;=2s" class='awrncrb'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>os thread creation</td>
                <td align="right" class='awrc'>5</td>
                <td align="right" headers="%ofTotalWaits &lt;32ms" class='awrclb'>83.3</td>
                <td align="right" headers="%ofTotalWaits &lt;64ms" class='awrc'>3.3</td>
                <td align="right" headers="%ofTotalWaits &lt;1/8s" class='awrc'>3.3</td>
                <td align="right" headers="%ofTotalWaits &lt;1/4s" class='awrc'>6.7</td>
                <td align="right" headers="%ofTotalWaits &lt;1/2s" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;1s" class='awrc'>3.3</td>
                <td align="right" headers="%ofTotalWaits &lt;2s" class='awrc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &gt;=2s" class='awrcrb'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>resmgr:cpu quantum</td>
                <td align="right" class='awrnc'>9</td>
                <td align="right" headers="%ofTotalWaits &lt;32ms" class='awrnclb'>71.9</td>
                <td align="right" headers="%ofTotalWaits &lt;64ms" class='awrnc'>9.4</td>
                <td align="right" headers="%ofTotalWaits &lt;1/8s" class='awrnc'>18.8</td>
                <td align="right" headers="%ofTotalWaits &lt;1/4s" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;1/2s" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;1s" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &lt;2s" class='awrnc'>&#160;</td>
                <td align="right" headers="%ofTotalWaits &gt;=2s" class='awrncrb'>&#160;</td>
            </tr>
        </table>
        <p/>
        <hr align="left" width="20%"/>
        <p/>
        <a class="awr" href="#21">Back to Wait Events Statistics</a>
        <br/>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <a class="awr" name="7430"></a>
        <h3 class="awr">Wait Event Histogram (up to 2 min)</h3>
        <p/>
        No data exists for this section of the report.
<p/>
        <a class="awr" href="#21">Back to Wait Events Statistics</a>
        <br/>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <a class="awr" name="7440"></a>
        <h3 class="awr">Wait Event Histogram (up to 1 hr)</h3>
        <p/>
        No data exists for this section of the report.
<p/>
        <a class="awr" href="#21">Back to Wait Events Statistics</a>
        <br/>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <a class="awr" name="5800"></a>
        <h3 class="awr">Service Statistics</h3>
        <ul>
            <li class="awr">ordered by DB Time</li>
        </ul>
        <table border="0" class="tdiff" summary="This table displays service statistics. It displays service names and corresponding DB time, DB CPU, Physical reads, logical reads.">
            <tr>
                <th class="awrbg" scope="col">Service Name</th>
                <th class="awrbg" scope="col">DB Time (s)</th>
                <th class="awrbg" scope="col">DB CPU (s)</th>
                <th class="awrbg" scope="col">Physical Reads (K)</th>
                <th class="awrbg" scope="col">Logical Reads (K)</th>
            </tr>
            <tr>
                <td scope="row" class='awrc'>SYS$USERS</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>3</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>SYS$BACKGROUND</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>1</td>
                <td align="right" class='awrnc'>33</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>prod</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>0</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>prodXDB</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>0</td>
            </tr>
        </table>
        <p/>
        <hr align="left" width="20%"/>
        <p/>
        <a class="awr" href="#21">Back to Wait Events Statistics</a>
        <br/>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <a class="awr" name="5820"></a>
        <h3 class="awr">Service Wait Class Stats</h3>
        <ul>
            <li class="awr">Wait Class info for services in the Service Statistics section.  </li>
            <li class="awr">Total Waits and Time Waited displayed for the following wait     classes:  User I/O, Concurrency, Administrative, Network </li>
            <li class="awr">Time Waited (Wt Time) in seconds</li>
        </ul>
        <table border="0" class="tdiff" summary="This table displays service wait class statistics. It displays user I/O total wait, user I/O wait time, concurrency total wait, concurrency wait time, etc.">
            <tr>
                <th class="awrbg" scope="col">Service Name</th>
                <th class="awrbg" scope="col">User I/O Total Wts</th>
                <th class="awrbg" scope="col">User I/O Wt Time</th>
                <th class="awrbg" scope="col">Concurcy Total Wts</th>
                <th class="awrbg" scope="col">Concurcy Wt Time</th>
                <th class="awrbg" scope="col">Admin Total Wts</th>
                <th class="awrbg" scope="col">Admin Wt Time</th>
                <th class="awrbg" scope="col">Network Total Wts</th>
                <th class="awrbg" scope="col">Network Wt Time</th>
            </tr>
            <tr>
                <td scope="row" class='awrc'>SYS$USERS</td>
                <td align="right" class='awrc'>113</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>5</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>33</td>
                <td align="right" class='awrc'>0</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>SYS$BACKGROUND</td>
                <td align="right" class='awrnc'>318</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>3</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>0</td>
            </tr>
        </table>
        <p/>
        <hr align="left" width="20%"/>
        <p/>
        <a class="awr" href="#21">Back to Wait Events Statistics</a>
        <br/>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <a class="awr" name="5840"></a>
        <h3 class="awr">Top 10 Channel Waits</h3>
        <ul>
            <li class="awr">Top 10 Channel Waits by wait time </li>
        </ul>
        <table border="0" class="tdiff" summary="This table displays top 10 Channel Watis by wait time.">
            <tr>
                <th class="awrbg" scope="col">Channel</th>
                <th class="awrbg" scope="col">Waits</th>
                <th class="awrbg" scope="col">Total Wait Time (s)</th>
                <th class="awrbg" scope="col">Avg Wait</th>
            </tr>
            <tr>
                <td scope="row" class='awrc'>RBR channel</td>
                <td align="right" class='awrc'>7</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>459.71us</td>
            </tr>
        </table>
        <p/>
        <hr align="left" width="20%"/>
        <p/>
        <a class="awr" href="#21">Back to Wait Events Statistics</a>
        <br/>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <a class="awr" name="2310"></a>
        <h3 class="awr">Top Process Types by Wait Class</h3>
        <ul>
            <li class="awr">This table displays top process types ordered by wait class</li>
        </ul>
        <table border="0" class="tdiff" summary="Top Process Types by Wait Class. . This table displays top process types ordered by wait class">
            <tr>
                <th class="awrbg" scope="col">Process Type</th>
                <th class="awrbg" scope="col">Description</th>
                <th class="awrbg" scope="col">Wait Class Type</th>
                <th class="awrbg" scope="col">Wait Time (sec)</th>
            </tr>
            <tr>
                <td scope="row" class='awrc'>CKPT</td>
                <td scope="row" class='awrc'>checkpoint</td>
                <td scope="row" class='awrc'>System I/O</td>
                <td align="right" class='awrc'>17.70</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>MMON</td>
                <td scope="row" class='awrnc'>Manageability Monitor Process</td>
                <td scope="row" class='awrnc'>System I/O</td>
                <td align="right" class='awrnc'>3.17</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>MMON</td>
                <td scope="row" class='awrc'>Manageability Monitor Process</td>
                <td scope="row" class='awrc'>Other</td>
                <td align="right" class='awrc'>2.68</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>DBW0</td>
                <td scope="row" class='awrnc'>db writer process 0</td>
                <td scope="row" class='awrnc'>System I/O</td>
                <td align="right" class='awrnc'>2.64</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>LGWR</td>
                <td scope="row" class='awrc'>Redo etc.</td>
                <td scope="row" class='awrc'>System I/O</td>
                <td align="right" class='awrc'>1.40</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>PSP0</td>
                <td scope="row" class='awrnc'>process spawner 0</td>
                <td scope="row" class='awrnc'>Other</td>
                <td align="right" class='awrnc'>1.20</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>QM*</td>
                <td scope="row" class='awrc'>QMON MS</td>
                <td scope="row" class='awrc'>Other</td>
                <td align="right" class='awrc'>0.93</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>M</td>
                <td scope="row" class='awrnc'>MMON slave class 1</td>
                <td scope="row" class='awrnc'>Scheduler</td>
                <td align="right" class='awrnc'>0.86</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>RVWR</td>
                <td scope="row" class='awrc'>Recovery Writer</td>
                <td scope="row" class='awrc'>System I/O</td>
                <td align="right" class='awrc'>0.63</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>M</td>
                <td scope="row" class='awrnc'>MMON slave class 1</td>
                <td scope="row" class='awrnc'>User I/O</td>
                <td align="right" class='awrnc'>0.27</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>MZ</td>
                <td scope="row" class='awrc'>MMON slave class 2</td>
                <td scope="row" class='awrc'>Commit</td>
                <td align="right" class='awrc'>0.15</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>&#160;</td>
                <td scope="row" class='awrnc'>Others (foregrounds + unclassified backgrounds)</td>
                <td scope="row" class='awrnc'>Commit</td>
                <td align="right" class='awrnc'>0.14</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>CJQ0</td>
                <td scope="row" class='awrc'>Job Queue Coordinator</td>
                <td scope="row" class='awrc'>Other</td>
                <td align="right" class='awrc'>0.13</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>&#160;</td>
                <td scope="row" class='awrnc'>Others (foregrounds + unclassified backgrounds)</td>
                <td scope="row" class='awrnc'>User I/O</td>
                <td align="right" class='awrnc'>0.09</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>J</td>
                <td scope="row" class='awrc'>Job queue slaves</td>
                <td scope="row" class='awrc'>User I/O</td>
                <td align="right" class='awrc'>0.08</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>J</td>
                <td scope="row" class='awrnc'>Job queue slaves</td>
                <td scope="row" class='awrnc'>Commit</td>
                <td align="right" class='awrnc'>0.05</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>M</td>
                <td scope="row" class='awrc'>MMON slave class 1</td>
                <td scope="row" class='awrc'>Other</td>
                <td align="right" class='awrc'>0.04</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>LGWR</td>
                <td scope="row" class='awrnc'>Redo etc.</td>
                <td scope="row" class='awrnc'>Other</td>
                <td align="right" class='awrnc'>0.02</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>SMON</td>
                <td scope="row" class='awrc'>System Monitor Process</td>
                <td scope="row" class='awrc'>User I/O</td>
                <td align="right" class='awrc'>0.02</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>W</td>
                <td scope="row" class='awrnc'>space management slave pool</td>
                <td scope="row" class='awrnc'>Other</td>
                <td align="right" class='awrnc'>0.02</td>
            </tr>
        </table>
        <p/>
        <hr align="left" width="20%"/>
        <p/>
        <a class="awr" href="#21">Back to Wait Events Statistics</a>
        <br/>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <a class="awr" name="2320"></a>
        <h3 class="awr">Top Process Types by CPU Used</h3>
        <ul>
            <li class="awr">This table displays top process types ordered by CPU time</li>
        </ul>
        <table border="0" class="tdiff" summary="Top Process Types by CPU Used. . This table displays top process types ordered by CPU time">
            <tr>
                <th class="awrbg" scope="col">Process Type</th>
                <th class="awrbg" scope="col">Description</th>
                <th class="awrbg" scope="col">CPU Time (sec)</th>
            </tr>
            <tr>
                <td scope="row" class='awrc'>VKTM</td>
                <td scope="row" class='awrc'>Virtual Keeper of TiMe process</td>
                <td align="right" class='awrc'>23.91</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>M</td>
                <td scope="row" class='awrnc'>MMON slave class 1</td>
                <td align="right" class='awrnc'>6.49</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>VKRM</td>
                <td scope="row" class='awrc'>Virtual sKeduler for Resource Manager</td>
                <td align="right" class='awrc'>3.46</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>CJQ0</td>
                <td scope="row" class='awrnc'>Job Queue Coordinator</td>
                <td align="right" class='awrnc'>2.42</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>DIA0</td>
                <td scope="row" class='awrc'>diagnosibility process 0</td>
                <td align="right" class='awrc'>1.25</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>MMNL</td>
                <td scope="row" class='awrnc'>Manageability Monitor Process 2</td>
                <td align="right" class='awrnc'>1.15</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>DBRM</td>
                <td scope="row" class='awrc'>DataBase Resource Manager</td>
                <td align="right" class='awrc'>0.59</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>MMON</td>
                <td scope="row" class='awrnc'>Manageability Monitor Process</td>
                <td align="right" class='awrnc'>0.52</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>CKPT</td>
                <td scope="row" class='awrc'>checkpoint</td>
                <td align="right" class='awrc'>0.42</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>GEN1</td>
                <td scope="row" class='awrnc'>generic1</td>
                <td align="right" class='awrnc'>0.36</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>W</td>
                <td scope="row" class='awrc'>space management slave pool</td>
                <td align="right" class='awrc'>0.35</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>MZ</td>
                <td scope="row" class='awrnc'>MMON slave class 2</td>
                <td align="right" class='awrnc'>0.28</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>PMAN</td>
                <td scope="row" class='awrc'>process manager</td>
                <td align="right" class='awrc'>0.23</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>PSP0</td>
                <td scope="row" class='awrnc'>process spawner 0</td>
                <td align="right" class='awrnc'>0.16</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>J</td>
                <td scope="row" class='awrc'>Job queue slaves</td>
                <td align="right" class='awrc'>0.16</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>Q*</td>
                <td scope="row" class='awrnc'>QMON MS</td>
                <td align="right" class='awrnc'>0.15</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>&#160;</td>
                <td scope="row" class='awrc'>Others (foregrounds + unclassified backgrounds)</td>
                <td align="right" class='awrc'>0.13</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>PMON</td>
                <td scope="row" class='awrnc'>process cleanup</td>
                <td align="right" class='awrnc'>0.12</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>DBW0</td>
                <td scope="row" class='awrc'>db writer process 0</td>
                <td align="right" class='awrc'>0.12</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>SMCO</td>
                <td scope="row" class='awrnc'>Space Manager Process</td>
                <td align="right" class='awrnc'>0.11</td>
            </tr>
        </table>
        <p/>
        <hr align="left" width="20%"/>
        <p/>
        <a class="awr" href="#21">Back to Wait Events Statistics</a>
        <br/>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <p/>
        <a class="awr" name="22"></a>
        <h2 class="awr">SQL Statistics
</h2>
        <ul>
            <li class="awr">
                <a class="awr" href="#400">SQL ordered by Elapsed Time</a>
            </li>
            <li class="awr">
                <a class="awr" href="#500">SQL ordered by CPU Time</a>
            </li>
            <li class="awr">
                <a class="awr" href="#550">SQL ordered by User I/O Wait Time</a>
            </li>
            <li class="awr">
                <a class="awr" href="#600">SQL ordered by Gets</a>
            </li>
            <li class="awr">
                <a class="awr" href="#700">SQL ordered by Reads</a>
            </li>
            <li class="awr">
                <a class="awr" href="#740">SQL ordered by Physical Reads (UnOptimized)</a>
            </li>
            <li class="awr">
                <a class="awr" href="#800">SQL ordered by Executions</a>
            </li>
            <li class="awr">
                <a class="awr" href="#900">SQL ordered by Parse Calls</a>
            </li>
            <li class="awr">
                <a class="awr" href="#1000">SQL ordered by Sharable Memory</a>
            </li>
            <li class="awr">
                <a class="awr" href="#1100">SQL ordered by Version Count</a>
            </li>
            <li class="awr">
                <a class="awr" href="#99997">Complete List of SQL Text</a>
            </li>
        </ul>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <a class="awr" name="400"></a>
        <h3 class="awr">SQL ordered by Elapsed Time</h3>
        <ul>
            <li class="awr">Resources reported for PL/SQL code includes the resources used by all SQL     statements called by the code. </li>
            <li class="awr">% Total DB Time is the Elapsed Time of the SQL statement divided     into the Total Database Time multiplied by 100 </li>
            <li class="awr">%Total - Elapsed Time  as a percentage of Total DB time </li>
            <li class="awr">%CPU   - CPU Time      as a percentage of Elapsed Time </li>
            <li class="awr">%IO    - User I/O Time as a percentage of Elapsed Time</li>
            <li class="awr">Captured SQL account for   1.2E+03% of Total DB Time (s):               0</li>
            <li class="awr">Captured PL/SQL account for   1.2E+03% of Total DB Time (s):               0</li>
        </ul>
        <table border="0" class="tdiff" summary="This table displays top SQL by elapsed time">
            <tr>
                <th class="awrbg" scope="col">Elapsed  Time (s)</th>
                <th class="awrbg" scope="col">Executions </th>
                <th class="awrbg" scope="col">Elapsed Time per Exec (s) </th>
                <th class="awrbg" scope="col">%Total</th>
                <th class="awrbg" scope="col">%CPU</th>
                <th class="awrbg" scope="col">%IO</th>
                <th class="awrbg" scope="col">SQL Id</th>
                <th class="awrbg" scope="col">SQL Module</th>
                <th class="awrbg" scope="col">SQL Text</th>
            </tr>
            <tr>
                <td align="right" class='awrc'>3.35</td>
                <td align="right" class='awrc'>10</td>
                <td align="right" class='awrc'>0.34</td>
                <td align="right" class='awrc'>945.60</td>
                <td align="right" class='awrc'>21.99</td>
                <td align="right" class='awrc'>0.00</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#22356bkgsdcnh">22356bkgsdcnh</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>SELECT COUNT(*) FROM X$KSPPI A...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>1.96</td>
                <td align="right" class='awrnc'>120</td>
                <td align="right" class='awrnc'>0.02</td>
                <td align="right" class='awrnc'>553.18</td>
                <td align="right" class='awrnc'>12.48</td>
                <td align="right" class='awrnc'>0.00</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#49s332uhbnsma">49s332uhbnsma</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>declare vsn varchar2(20); beg...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>0.98</td>
                <td align="right" class='awrc'>4</td>
                <td align="right" class='awrc'>0.24</td>
                <td align="right" class='awrc'>275.83</td>
                <td align="right" class='awrc'>28.14</td>
                <td align="right" class='awrc'>0.00</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#1fvsn5j51ugz3">1fvsn5j51ugz3</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>begin dbms_rcvman.resetAll; e...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>0.48</td>
                <td align="right" class='awrnc'>4</td>
                <td align="right" class='awrnc'>0.12</td>
                <td align="right" class='awrnc'>134.41</td>
                <td align="right" class='awrnc'>49.89</td>
                <td align="right" class='awrnc'>0.00</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#28bgqbzpa87xf">28bgqbzpa87xf</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>declare policy varchar2(512);...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>0.37</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" class='awrc'>0.37</td>
                <td align="right" class='awrc'>103.08</td>
                <td align="right" class='awrc'>73.86</td>
                <td align="right" class='awrc'>20.94</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#a95n8p4vpxmps">a95n8p4vpxmps</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>begin prvt_hdm.execute_slave_a...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>0.35</td>
                <td align="right" class='awrnc'>1</td>
                <td align="right" class='awrnc'>0.35</td>
                <td align="right" class='awrnc'>99.38</td>
                <td align="right" class='awrnc'>75.76</td>
                <td align="right" class='awrnc'>21.62</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#drktaf71uygnb">drktaf71uygnb</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>BEGIN sys.prvt_hdm.auto_execut...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>0.18</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" class='awrc'>0.18</td>
                <td align="right" class='awrc'>49.73</td>
                <td align="right" class='awrc'>92.07</td>
                <td align="right" class='awrc'>0.00</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#9qrhhm7pf2ghv">9qrhhm7pf2ghv</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>insert into wrh$_mvparameter (...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>0.12</td>
                <td align="right" class='awrnc'>4</td>
                <td align="right" class='awrnc'>0.03</td>
                <td align="right" class='awrnc'>33.77</td>
                <td align="right" class='awrnc'>8.01</td>
                <td align="right" class='awrnc'>0.00</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#d1m8g1r0jntpj">d1m8g1r0jntpj</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>begin :vsn_min := dbms_backup...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>0.11</td>
                <td align="right" class='awrc'>172</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>32.38</td>
                <td align="right" class='awrc'>21.96</td>
                <td align="right" class='awrc'>0.27</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#3dbzmtf9ahvzt">3dbzmtf9ahvzt</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>merge /* KSXM:OPTIM_DML_INF */...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>0.11</td>
                <td align="right" class='awrnc'>1</td>
                <td align="right" class='awrnc'>0.11</td>
                <td align="right" class='awrnc'>31.73</td>
                <td align="right" class='awrnc'>47.34</td>
                <td align="right" class='awrnc'>67.99</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#bvv2ffv48yq76">bvv2ffv48yq76</a>
                </td>
                <td class='awrnc'>DBMS_SCHEDULER
</td>
                <td class='awrnc'>DECLARE job BINARY_INTEGER := ...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>0.05</td>
                <td align="right" class='awrc'>108</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>14.19</td>
                <td align="right" class='awrc'>34.11</td>
                <td align="right" class='awrc'>0.00</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#aykvshm7zsabd">aykvshm7zsabd</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>select size_for_estimate, size...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>0.04</td>
                <td align="right" class='awrnc'>10</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>12.56</td>
                <td align="right" class='awrnc'>36.48</td>
                <td align="right" class='awrnc'>96.12</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#03guhbfpak0w7">03guhbfpak0w7</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>select /*+ index(idl_ub1$ i_id...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>0.04</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" class='awrc'>0.04</td>
                <td align="right" class='awrc'>10.03</td>
                <td align="right" class='awrc'>55.26</td>
                <td align="right" class='awrc'>35.67</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#bjck50zs3nc95">bjck50zs3nc95</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>insert into WRH$_SYSSTAT (dbid...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>0.03</td>
                <td align="right" class='awrnc'>1</td>
                <td align="right" class='awrnc'>0.03</td>
                <td align="right" class='awrnc'>9.77</td>
                <td align="right" class='awrnc'>46.25</td>
                <td align="right" class='awrnc'>72.58</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#c9059z5ksrf1x">c9059z5ksrf1x</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>insert into wrh$_latch (dbid, ...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>0.03</td>
                <td align="right" class='awrc'>108</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>8.97</td>
                <td align="right" class='awrc'>73.65</td>
                <td align="right" class='awrc'>0.00</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#5yv7yvjgjxugg">5yv7yvjgjxugg</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>select TIME_WAITED_MICRO from ...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>0.03</td>
                <td align="right" class='awrnc'>6</td>
                <td align="right" class='awrnc'>0.01</td>
                <td align="right" class='awrnc'>8.86</td>
                <td align="right" class='awrnc'>13.47</td>
                <td align="right" class='awrnc'>0.00</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#9x2prazfz86dz">9x2prazfz86dz</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>select s.file#, s.block#, s.t...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>0.03</td>
                <td align="right" class='awrc'>108</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>8.05</td>
                <td align="right" class='awrc'>59.69</td>
                <td align="right" class='awrc'>0.00</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#772s25v1y0x8k">772s25v1y0x8k</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>select shared_pool_size_for_es...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>0.03</td>
                <td align="right" class='awrnc'>24</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>7.75</td>
                <td align="right" class='awrnc'>64.34</td>
                <td align="right" class='awrnc'>80.11</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#3un99a0zwp4vd">3un99a0zwp4vd</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>select owner#, name, namespace...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>0.03</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" class='awrc'>0.03</td>
                <td align="right" class='awrc'>7.70</td>
                <td align="right" class='awrc'>108.48</td>
                <td align="right" class='awrc'>0.00</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#6wm3n4d7bnddg">6wm3n4d7bnddg</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>SELECT source, (case when tim...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>0.03</td>
                <td align="right" class='awrnc'>1</td>
                <td align="right" class='awrnc'>0.03</td>
                <td align="right" class='awrnc'>7.43</td>
                <td align="right" class='awrnc'>79.75</td>
                <td align="right" class='awrnc'>25.15</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#djpp498nvsryc">djpp498nvsryc</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>insert into wrh$_parameter (db...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>0.02</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" class='awrc'>0.02</td>
                <td align="right" class='awrc'>6.99</td>
                <td align="right" class='awrc'>23.05</td>
                <td align="right" class='awrc'>77.22</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#6dnx0v6dtg4xj">6dnx0v6dtg4xj</a>
                </td>
                <td class='awrc'>SQL*Plus
</td>
                <td class='awrc'>select * from empTest</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>0.02</td>
                <td align="right" class='awrnc'>2</td>
                <td align="right" class='awrnc'>0.01</td>
                <td align="right" class='awrnc'>6.54</td>
                <td align="right" class='awrnc'>14.45</td>
                <td align="right" class='awrnc'>87.22</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#59bzmywfuhpdd">59bzmywfuhpdd</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>insert into syn$(obj#, node, o...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>0.02</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" class='awrc'>0.02</td>
                <td align="right" class='awrc'>6.41</td>
                <td align="right" class='awrc'>37.77</td>
                <td align="right" class='awrc'>63.25</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#42wvnhv3f6tj3">42wvnhv3f6tj3</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>insert into wrh$_sysmetric_his...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>0.02</td>
                <td align="right" class='awrnc'>4</td>
                <td align="right" class='awrnc'>0.01</td>
                <td align="right" class='awrnc'>6.04</td>
                <td align="right" class='awrnc'>27.59</td>
                <td align="right" class='awrnc'>89.37</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#dbvj6jc977hqh">dbvj6jc977hqh</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>insert /* QOSD */ into exp_hea...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>0.02</td>
                <td align="right" class='awrc'>4</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>5.58</td>
                <td align="right" class='awrc'>16.04</td>
                <td align="right" class='awrc'>0.00</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#5pj6mtazkhmdd">5pj6mtazkhmdd</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>BEGIN /* KSXM:FLUSH DML_MON */...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>0.02</td>
                <td align="right" class='awrnc'>11</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>5.24</td>
                <td align="right" class='awrnc'>7.32</td>
                <td align="right" class='awrnc'>91.89</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#9wncfacx0nj9h">9wncfacx0nj9h</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>insert into smon_scn_time (thr...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>0.02</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" class='awrc'>0.02</td>
                <td align="right" class='awrc'>5.24</td>
                <td align="right" class='awrc'>76.84</td>
                <td align="right" class='awrc'>26.49</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#45bv8pz1znkhr">45bv8pz1znkhr</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>UPDATE WRI$_ADV_RECOMMENDATION...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>0.02</td>
                <td align="right" class='awrnc'>1</td>
                <td align="right" class='awrnc'>0.02</td>
                <td align="right" class='awrnc'>4.79</td>
                <td align="right" class='awrnc'>95.15</td>
                <td align="right" class='awrnc'>5.79</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#27n0vbh39masa">27n0vbh39masa</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>insert into wrh$_sgastat (dbid...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>0.02</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" class='awrc'>0.02</td>
                <td align="right" class='awrc'>4.61</td>
                <td align="right" class='awrc'>47.59</td>
                <td align="right" class='awrc'>0.00</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#5n48v6nam7jg2">5n48v6nam7jg2</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>insert into wrh$_instance_reco...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>0.02</td>
                <td align="right" class='awrnc'>38</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>4.43</td>
                <td align="right" class='awrnc'>226.02</td>
                <td align="right" class='awrnc'>88.30</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#2sxqgx5hx76qr">2sxqgx5hx76qr</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>select /*+ rule */ bucket, end...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>0.02</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" class='awrc'>0.02</td>
                <td align="right" class='awrc'>4.33</td>
                <td align="right" class='awrc'>70.64</td>
                <td align="right" class='awrc'>0.11</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#717y2t45jxz4d">717y2t45jxz4d</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>UPDATE WRI$_ADV_FINDINGS SET F...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>0.01</td>
                <td align="right" class='awrnc'>1</td>
                <td align="right" class='awrnc'>0.01</td>
                <td align="right" class='awrnc'>4.09</td>
                <td align="right" class='awrnc'>59.90</td>
                <td align="right" class='awrnc'>0.00</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#0t8r6zfvavaz5">0t8r6zfvavaz5</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>insert into wrh$_memory_target...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>0.01</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" class='awrc'>0.01</td>
                <td align="right" class='awrc'>4.04</td>
                <td align="right" class='awrc'>62.53</td>
                <td align="right" class='awrc'>0.00</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#b13g21mgg8y98">b13g21mgg8y98</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>insert /* KSXM:TAKE_SNPSHOT */...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>0.01</td>
                <td align="right" class='awrnc'>24</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>3.89</td>
                <td align="right" class='awrnc'>34.46</td>
                <td align="right" class='awrnc'>88.81</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#8swypbbr0m372">8swypbbr0m372</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>select order#, columns, types ...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>0.01</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" class='awrc'>0.01</td>
                <td align="right" class='awrc'>3.86</td>
                <td align="right" class='awrc'>91.38</td>
                <td align="right" class='awrc'>60.98</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#7cv2t2gpf2zkj">7cv2t2gpf2zkj</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>insert into wrh$_con_sys_time_...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>0.01</td>
                <td align="right" class='awrnc'>148</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>2.89</td>
                <td align="right" class='awrnc'>39.08</td>
                <td align="right" class='awrnc'>0.00</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#f3ww8rgva3hrs">f3ww8rgva3hrs</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>update /* KSXM:FLUSH COL */ sy...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>0.01</td>
                <td align="right" class='awrc'>2</td>
                <td align="right" class='awrc'>0.01</td>
                <td align="right" class='awrc'>2.84</td>
                <td align="right" class='awrc'>24.21</td>
                <td align="right" class='awrc'>0.00</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#091fb1shwqyn8">091fb1shwqyn8</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>select o.owner#, o.name, o.nam...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>0.01</td>
                <td align="right" class='awrnc'>113</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>2.62</td>
                <td align="right" class='awrnc'>58.44</td>
                <td align="right" class='awrnc'>0.00</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#f7xnvp44nukp7">f7xnvp44nukp7</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>insert into wrm$_snapshot_deta...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>0.01</td>
                <td align="right" class='awrc'>54</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>2.08</td>
                <td align="right" class='awrc'>79.97</td>
                <td align="right" class='awrc'>0.00</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#cgtc5gb7c4g07">cgtc5gb7c4g07</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>select dbid, status_flag from ...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>0.01</td>
                <td align="right" class='awrnc'>2</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>1.91</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>0.00</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#dg0yzvqbxwkps">dg0yzvqbxwkps</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>SELECT dbin.instance_number, d...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>0.01</td>
                <td align="right" class='awrc'>148</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>1.76</td>
                <td align="right" class='awrc'>34.52</td>
                <td align="right" class='awrc'>0.00</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#1rpgk59t8pvs6">1rpgk59t8pvs6</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>begin dbms_output.get_line(:l...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>0.01</td>
                <td align="right" class='awrnc'>59</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>1.63</td>
                <td align="right" class='awrnc'>58.22</td>
                <td align="right" class='awrnc'>55.03</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#acmvv4fhdc9zh">acmvv4fhdc9zh</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>select obj#, type#, ctime, mti...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>0.01</td>
                <td align="right" class='awrc'>108</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>1.46</td>
                <td align="right" class='awrc'>87.44</td>
                <td align="right" class='awrc'>0.00</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#gjaap3w3qbf8c">gjaap3w3qbf8c</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>select count(*) from ilmobj$ w...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>0.01</td>
                <td align="right" class='awrnc'>1</td>
                <td align="right" class='awrnc'>0.01</td>
                <td align="right" class='awrnc'>1.44</td>
                <td align="right" class='awrnc'>238.38</td>
                <td align="right" class='awrnc'>7.08</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#9gumgzs3rf5cw">9gumgzs3rf5cw</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>insert into WRH$_EVENT_HISTOGR...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>1.37</td>
                <td align="right" class='awrc'>36.20</td>
                <td align="right" class='awrc'>0.00</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#f705bwx3q0ydq">f705bwx3q0ydq</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>select count(*) from dba_autot...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>54</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>1.30</td>
                <td align="right" class='awrnc'>65.38</td>
                <td align="right" class='awrnc'>0.00</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#c9umxngkc3byq">c9umxngkc3byq</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>select sql_id, sql_exec_id, db...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>3</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>1.20</td>
                <td align="right" class='awrc'>74.09</td>
                <td align="right" class='awrc'>0.00</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#c5pf32b3arczh">c5pf32b3arczh</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>select '&quot;'||name||'&quot;'||decode...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>1</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>1.07</td>
                <td align="right" class='awrnc'>34.81</td>
                <td align="right" class='awrnc'>0.00</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#9sg6u8xys290z">9sg6u8xys290z</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>select count(*) num_enabled, s...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>20</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>1.04</td>
                <td align="right" class='awrc'>42.53</td>
                <td align="right" class='awrc'>48.72</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#g0t052az3rx44">g0t052az3rx44</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>select name, intcol#, segcol#,...</td>
            </tr>
        </table>
        <p/>
        <hr align="left" width="20%"/>
        <p/>
        <a class="awr" href="#22">Back to SQL Statistics</a>
        <br/>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <a class="awr" name="500"></a>
        <h3 class="awr">SQL ordered by CPU Time</h3>
        <ul>
            <li class="awr">Resources reported for PL/SQL code includes the resources used by all SQL     statements called by the code. </li>
            <li class="awr">%Total - CPU Time      as a percentage of Total DB CPU </li>
            <li class="awr">%CPU   - CPU Time      as a percentage of Elapsed Time </li>
            <li class="awr">%IO    - User I/O Time as a percentage of Elapsed Time</li>
            <li class="awr">Captured SQL account for   1.1E+03% of Total CPU Time (s):               0</li>
            <li class="awr">Captured PL/SQL account for   1.2E+03% of Total CPU Time (s):               0</li>
        </ul>
        <table border="0" class="tdiff" summary="This table displays top SQL by CPU time">
            <tr>
                <th class="awrbg" scope="col">CPU    Time (s)</th>
                <th class="awrbg" scope="col">Executions </th>
                <th class="awrbg" scope="col">CPU per  Exec (s)</th>
                <th class="awrbg" scope="col">%Total</th>
                <th class="awrbg" scope="col">Elapsed  Time (s)</th>
                <th class="awrbg" scope="col">%CPU</th>
                <th class="awrbg" scope="col">%IO</th>
                <th class="awrbg" scope="col">SQL Id</th>
                <th class="awrbg" scope="col">SQL Module</th>
                <th class="awrbg" scope="col">SQL Text</th>
            </tr>
            <tr>
                <td align="right" class='awrc'>0.74</td>
                <td align="right" class='awrc'>10</td>
                <td align="right" class='awrc'>0.07</td>
                <td align="right" class='awrc'>623.39</td>
                <td align="right" class='awrc'>3.35</td>
                <td align="right" class='awrc'>21.99</td>
                <td align="right" class='awrc'>0.00</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#22356bkgsdcnh">22356bkgsdcnh</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>SELECT COUNT(*) FROM X$KSPPI A...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>0.28</td>
                <td align="right" class='awrnc'>4</td>
                <td align="right" class='awrnc'>0.07</td>
                <td align="right" class='awrnc'>232.77</td>
                <td align="right" class='awrnc'>0.98</td>
                <td align="right" class='awrnc'>28.14</td>
                <td align="right" class='awrnc'>0.00</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#1fvsn5j51ugz3">1fvsn5j51ugz3</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>begin dbms_rcvman.resetAll; e...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>0.27</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" class='awrc'>0.27</td>
                <td align="right" class='awrc'>228.29</td>
                <td align="right" class='awrc'>0.37</td>
                <td align="right" class='awrc'>73.86</td>
                <td align="right" class='awrc'>20.94</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#a95n8p4vpxmps">a95n8p4vpxmps</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>begin prvt_hdm.execute_slave_a...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>0.27</td>
                <td align="right" class='awrnc'>1</td>
                <td align="right" class='awrnc'>0.27</td>
                <td align="right" class='awrnc'>225.75</td>
                <td align="right" class='awrnc'>0.35</td>
                <td align="right" class='awrnc'>75.76</td>
                <td align="right" class='awrnc'>21.62</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#drktaf71uygnb">drktaf71uygnb</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>BEGIN sys.prvt_hdm.auto_execut...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>0.24</td>
                <td align="right" class='awrc'>120</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>207.05</td>
                <td align="right" class='awrc'>1.96</td>
                <td align="right" class='awrc'>12.48</td>
                <td align="right" class='awrc'>0.00</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#49s332uhbnsma">49s332uhbnsma</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>declare vsn varchar2(20); beg...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>0.24</td>
                <td align="right" class='awrnc'>4</td>
                <td align="right" class='awrnc'>0.06</td>
                <td align="right" class='awrnc'>201.09</td>
                <td align="right" class='awrnc'>0.48</td>
                <td align="right" class='awrnc'>49.89</td>
                <td align="right" class='awrnc'>0.00</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#28bgqbzpa87xf">28bgqbzpa87xf</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>declare policy varchar2(512);...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>0.16</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" class='awrc'>0.16</td>
                <td align="right" class='awrc'>137.30</td>
                <td align="right" class='awrc'>0.18</td>
                <td align="right" class='awrc'>92.07</td>
                <td align="right" class='awrc'>0.00</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#9qrhhm7pf2ghv">9qrhhm7pf2ghv</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>insert into wrh$_mvparameter (...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>0.05</td>
                <td align="right" class='awrnc'>1</td>
                <td align="right" class='awrnc'>0.05</td>
                <td align="right" class='awrnc'>45.04</td>
                <td align="right" class='awrnc'>0.11</td>
                <td align="right" class='awrnc'>47.34</td>
                <td align="right" class='awrnc'>67.99</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#bvv2ffv48yq76">bvv2ffv48yq76</a>
                </td>
                <td class='awrnc'>DBMS_SCHEDULER
</td>
                <td class='awrnc'>DECLARE job BINARY_INTEGER := ...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>0.04</td>
                <td align="right" class='awrc'>38</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>30.05</td>
                <td align="right" class='awrc'>0.02</td>
                <td align="right" class='awrc'>226.02</td>
                <td align="right" class='awrc'>88.30</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#2sxqgx5hx76qr">2sxqgx5hx76qr</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>select /*+ rule */ bucket, end...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>0.03</td>
                <td align="right" class='awrnc'>1</td>
                <td align="right" class='awrnc'>0.03</td>
                <td align="right" class='awrnc'>25.04</td>
                <td align="right" class='awrnc'>0.03</td>
                <td align="right" class='awrnc'>108.48</td>
                <td align="right" class='awrnc'>0.00</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#6wm3n4d7bnddg">6wm3n4d7bnddg</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>SELECT source, (case when tim...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>0.03</td>
                <td align="right" class='awrc'>172</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>21.33</td>
                <td align="right" class='awrc'>0.11</td>
                <td align="right" class='awrc'>21.96</td>
                <td align="right" class='awrc'>0.27</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#3dbzmtf9ahvzt">3dbzmtf9ahvzt</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>merge /* KSXM:OPTIM_DML_INF */...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>0.02</td>
                <td align="right" class='awrnc'>108</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>19.80</td>
                <td align="right" class='awrnc'>0.03</td>
                <td align="right" class='awrnc'>73.65</td>
                <td align="right" class='awrnc'>0.00</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#5yv7yvjgjxugg">5yv7yvjgjxugg</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>select TIME_WAITED_MICRO from ...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>0.02</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" class='awrc'>0.02</td>
                <td align="right" class='awrc'>17.77</td>
                <td align="right" class='awrc'>0.03</td>
                <td align="right" class='awrc'>79.75</td>
                <td align="right" class='awrc'>25.15</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#djpp498nvsryc">djpp498nvsryc</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>insert into wrh$_parameter (db...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>0.02</td>
                <td align="right" class='awrnc'>1</td>
                <td align="right" class='awrnc'>0.02</td>
                <td align="right" class='awrnc'>16.61</td>
                <td align="right" class='awrnc'>0.04</td>
                <td align="right" class='awrnc'>55.26</td>
                <td align="right" class='awrnc'>35.67</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#bjck50zs3nc95">bjck50zs3nc95</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>insert into WRH$_SYSSTAT (dbid...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>0.02</td>
                <td align="right" class='awrc'>24</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>14.96</td>
                <td align="right" class='awrc'>0.03</td>
                <td align="right" class='awrc'>64.34</td>
                <td align="right" class='awrc'>80.11</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#3un99a0zwp4vd">3un99a0zwp4vd</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>select owner#, name, namespace...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>0.02</td>
                <td align="right" class='awrnc'>108</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>14.52</td>
                <td align="right" class='awrnc'>0.05</td>
                <td align="right" class='awrnc'>34.11</td>
                <td align="right" class='awrnc'>0.00</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#aykvshm7zsabd">aykvshm7zsabd</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>select size_for_estimate, size...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>0.02</td>
                <td align="right" class='awrc'>108</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>14.41</td>
                <td align="right" class='awrc'>0.03</td>
                <td align="right" class='awrc'>59.69</td>
                <td align="right" class='awrc'>0.00</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#772s25v1y0x8k">772s25v1y0x8k</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>select shared_pool_size_for_es...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>0.02</td>
                <td align="right" class='awrnc'>10</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>13.74</td>
                <td align="right" class='awrnc'>0.04</td>
                <td align="right" class='awrnc'>36.48</td>
                <td align="right" class='awrnc'>96.12</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#03guhbfpak0w7">03guhbfpak0w7</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>select /*+ index(idl_ub1$ i_id...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>0.02</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" class='awrc'>0.02</td>
                <td align="right" class='awrc'>13.67</td>
                <td align="right" class='awrc'>0.02</td>
                <td align="right" class='awrc'>95.15</td>
                <td align="right" class='awrc'>5.79</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#27n0vbh39masa">27n0vbh39masa</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>insert into wrh$_sgastat (dbid...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>0.02</td>
                <td align="right" class='awrnc'>1</td>
                <td align="right" class='awrnc'>0.02</td>
                <td align="right" class='awrnc'>13.55</td>
                <td align="right" class='awrnc'>0.03</td>
                <td align="right" class='awrnc'>46.25</td>
                <td align="right" class='awrnc'>72.58</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#c9059z5ksrf1x">c9059z5ksrf1x</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>insert into wrh$_latch (dbid, ...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>0.01</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" class='awrc'>0.01</td>
                <td align="right" class='awrc'>12.07</td>
                <td align="right" class='awrc'>0.02</td>
                <td align="right" class='awrc'>76.84</td>
                <td align="right" class='awrc'>26.49</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#45bv8pz1znkhr">45bv8pz1znkhr</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>UPDATE WRI$_ADV_RECOMMENDATION...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>0.01</td>
                <td align="right" class='awrnc'>1</td>
                <td align="right" class='awrnc'>0.01</td>
                <td align="right" class='awrnc'>10.57</td>
                <td align="right" class='awrnc'>0.01</td>
                <td align="right" class='awrnc'>91.38</td>
                <td align="right" class='awrnc'>60.98</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#7cv2t2gpf2zkj">7cv2t2gpf2zkj</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>insert into wrh$_con_sys_time_...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>0.01</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" class='awrc'>0.01</td>
                <td align="right" class='awrc'>10.28</td>
                <td align="right" class='awrc'>0.01</td>
                <td align="right" class='awrc'>238.38</td>
                <td align="right" class='awrc'>7.08</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#9gumgzs3rf5cw">9gumgzs3rf5cw</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>insert into WRH$_EVENT_HISTOGR...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>0.01</td>
                <td align="right" class='awrnc'>1</td>
                <td align="right" class='awrnc'>0.01</td>
                <td align="right" class='awrnc'>9.18</td>
                <td align="right" class='awrnc'>0.02</td>
                <td align="right" class='awrnc'>70.64</td>
                <td align="right" class='awrnc'>0.11</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#717y2t45jxz4d">717y2t45jxz4d</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>UPDATE WRI$_ADV_FINDINGS SET F...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>0.01</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" class='awrc'>0.01</td>
                <td align="right" class='awrc'>8.37</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>470.07</td>
                <td align="right" class='awrc'>0.00</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#31j925vg40xzr">31j925vg40xzr</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>SELECT status#, last_execution...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>0.01</td>
                <td align="right" class='awrnc'>30</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>8.36</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>891.43</td>
                <td align="right" class='awrnc'>0.00</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#grwydz59pu6mc">grwydz59pu6mc</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>select text from view$ where r...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>0.01</td>
                <td align="right" class='awrc'>4</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>8.11</td>
                <td align="right" class='awrc'>0.12</td>
                <td align="right" class='awrc'>8.01</td>
                <td align="right" class='awrc'>0.00</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#d1m8g1r0jntpj">d1m8g1r0jntpj</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>begin :vsn_min := dbms_backup...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>0.01</td>
                <td align="right" class='awrnc'>2</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>7.76</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>366.87</td>
                <td align="right" class='awrnc'>0.00</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#aca4xvmz0rzup">aca4xvmz0rzup</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>SELECT DISTINCT e.instance_nu...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>0.01</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" class='awrc'>0.01</td>
                <td align="right" class='awrc'>7.58</td>
                <td align="right" class='awrc'>0.01</td>
                <td align="right" class='awrc'>62.53</td>
                <td align="right" class='awrc'>0.00</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#b13g21mgg8y98">b13g21mgg8y98</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>insert /* KSXM:TAKE_SNPSHOT */...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>0.01</td>
                <td align="right" class='awrnc'>1</td>
                <td align="right" class='awrnc'>0.01</td>
                <td align="right" class='awrnc'>7.35</td>
                <td align="right" class='awrnc'>0.01</td>
                <td align="right" class='awrnc'>59.90</td>
                <td align="right" class='awrnc'>0.00</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#0t8r6zfvavaz5">0t8r6zfvavaz5</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>insert into wrh$_memory_target...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>0.01</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" class='awrc'>0.01</td>
                <td align="right" class='awrc'>7.25</td>
                <td align="right" class='awrc'>0.02</td>
                <td align="right" class='awrc'>37.77</td>
                <td align="right" class='awrc'>63.25</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#42wvnhv3f6tj3">42wvnhv3f6tj3</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>insert into wrh$_sysmetric_his...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>0.01</td>
                <td align="right" class='awrnc'>1</td>
                <td align="right" class='awrnc'>0.01</td>
                <td align="right" class='awrnc'>6.58</td>
                <td align="right" class='awrnc'>0.02</td>
                <td align="right" class='awrnc'>47.59</td>
                <td align="right" class='awrnc'>0.00</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#5n48v6nam7jg2">5n48v6nam7jg2</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>insert into wrh$_instance_reco...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>0.01</td>
                <td align="right" class='awrc'>4</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>5.00</td>
                <td align="right" class='awrc'>0.02</td>
                <td align="right" class='awrc'>27.59</td>
                <td align="right" class='awrc'>89.37</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#dbvj6jc977hqh">dbvj6jc977hqh</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>insert /* QOSD */ into exp_hea...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>0.01</td>
                <td align="right" class='awrnc'>54</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>5.00</td>
                <td align="right" class='awrnc'>0.01</td>
                <td align="right" class='awrnc'>79.97</td>
                <td align="right" class='awrnc'>0.00</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#cgtc5gb7c4g07">cgtc5gb7c4g07</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>select dbid, status_flag from ...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>0.01</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" class='awrc'>0.01</td>
                <td align="right" class='awrc'>4.83</td>
                <td align="right" class='awrc'>0.02</td>
                <td align="right" class='awrc'>23.05</td>
                <td align="right" class='awrc'>77.22</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#6dnx0v6dtg4xj">6dnx0v6dtg4xj</a>
                </td>
                <td class='awrc'>SQL*Plus
</td>
                <td class='awrc'>select * from empTest</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>0.01</td>
                <td align="right" class='awrnc'>113</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>4.59</td>
                <td align="right" class='awrnc'>0.01</td>
                <td align="right" class='awrnc'>58.44</td>
                <td align="right" class='awrnc'>0.00</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#f7xnvp44nukp7">f7xnvp44nukp7</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>insert into wrm$_snapshot_deta...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>24</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>4.02</td>
                <td align="right" class='awrc'>0.01</td>
                <td align="right" class='awrc'>34.46</td>
                <td align="right" class='awrc'>88.81</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#8swypbbr0m372">8swypbbr0m372</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>select order#, columns, types ...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>108</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>3.82</td>
                <td align="right" class='awrnc'>0.01</td>
                <td align="right" class='awrnc'>87.44</td>
                <td align="right" class='awrnc'>0.00</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#gjaap3w3qbf8c">gjaap3w3qbf8c</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>select count(*) from ilmobj$ w...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>6</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>3.58</td>
                <td align="right" class='awrc'>0.03</td>
                <td align="right" class='awrc'>13.47</td>
                <td align="right" class='awrc'>0.00</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#9x2prazfz86dz">9x2prazfz86dz</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>select s.file#, s.block#, s.t...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>148</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>3.38</td>
                <td align="right" class='awrnc'>0.01</td>
                <td align="right" class='awrnc'>39.08</td>
                <td align="right" class='awrnc'>0.00</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#f3ww8rgva3hrs">f3ww8rgva3hrs</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>update /* KSXM:FLUSH COL */ sy...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>59</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>2.84</td>
                <td align="right" class='awrc'>0.01</td>
                <td align="right" class='awrc'>58.22</td>
                <td align="right" class='awrc'>55.03</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#acmvv4fhdc9zh">acmvv4fhdc9zh</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>select obj#, type#, ctime, mti...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>2</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>2.83</td>
                <td align="right" class='awrnc'>0.02</td>
                <td align="right" class='awrnc'>14.45</td>
                <td align="right" class='awrnc'>87.22</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#59bzmywfuhpdd">59bzmywfuhpdd</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>insert into syn$(obj#, node, o...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>11</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>2.74</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>171.75</td>
                <td align="right" class='awrc'>0.00</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#c3utnxsnrx8tk">c3utnxsnrx8tk</a>
                </td>
                <td class='awrc'>DBMS_SCHEDULER
</td>
                <td class='awrc'>update obj$ set obj#=:4, type#...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>4</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>2.69</td>
                <td align="right" class='awrnc'>0.02</td>
                <td align="right" class='awrnc'>16.04</td>
                <td align="right" class='awrnc'>0.00</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#5pj6mtazkhmdd">5pj6mtazkhmdd</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>BEGIN /* KSXM:FLUSH DML_MON */...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>3</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>2.67</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>74.09</td>
                <td align="right" class='awrc'>0.00</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#c5pf32b3arczh">c5pf32b3arczh</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>select '&quot;'||name||'&quot;'||decode...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>54</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>2.55</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>65.38</td>
                <td align="right" class='awrnc'>0.00</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#c9umxngkc3byq">c9umxngkc3byq</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>select sql_id, sql_exec_id, db...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>2.29</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>96.78</td>
                <td align="right" class='awrc'>0.00</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#ct6c4h224pxgz">ct6c4h224pxgz</a>
                </td>
                <td class='awrc'>sqlplus@localhost.localdomain (TNS V1-V3)
</td>
                <td class='awrc'>BEGIN BEGIN IF (sys.is_vpd_ena...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>2</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>2.06</td>
                <td align="right" class='awrnc'>0.01</td>
                <td align="right" class='awrnc'>24.21</td>
                <td align="right" class='awrnc'>0.00</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#091fb1shwqyn8">091fb1shwqyn8</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>select o.owner#, o.name, o.nam...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>148</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>1.82</td>
                <td align="right" class='awrc'>0.01</td>
                <td align="right" class='awrc'>34.52</td>
                <td align="right" class='awrc'>0.00</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#1rpgk59t8pvs6">1rpgk59t8pvs6</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>begin dbms_output.get_line(:l...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>22</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>1.72</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>73.85</td>
                <td align="right" class='awrnc'>0.00</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#f5yv529g61agb">f5yv529g61agb</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>update wrm$_wr_control set sna...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>2</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>1.57</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>71.84</td>
                <td align="right" class='awrc'>0.00</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#cvfzdcvq3ck9b">cvfzdcvq3ck9b</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>delete from plscope_action$ wh...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>1</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>1.49</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>36.20</td>
                <td align="right" class='awrnc'>0.00</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#f705bwx3q0ydq">f705bwx3q0ydq</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>select count(*) from dba_autot...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>20</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>1.33</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>42.53</td>
                <td align="right" class='awrc'>48.72</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#g0t052az3rx44">g0t052az3rx44</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>select name, intcol#, segcol#,...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>11</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>1.15</td>
                <td align="right" class='awrnc'>0.02</td>
                <td align="right" class='awrnc'>7.32</td>
                <td align="right" class='awrnc'>91.89</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#9wncfacx0nj9h">9wncfacx0nj9h</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>insert into smon_scn_time (thr...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>15</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>1.12</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>146.41</td>
                <td align="right" class='awrc'>0.00</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#5u7g54s63p4ts">5u7g54s63p4ts</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>select toid from type$ where p...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>1</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>1.11</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>34.81</td>
                <td align="right" class='awrnc'>0.00</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#9sg6u8xys290z">9sg6u8xys290z</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>select count(*) num_enabled, s...</td>
            </tr>
        </table>
        <p/>
        <hr align="left" width="20%"/>
        <p/>
        <a class="awr" href="#22">Back to SQL Statistics</a>
        <br/>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <a class="awr" name="550"></a>
        <h3 class="awr">SQL ordered by User I/O Wait Time</h3>
        <ul>
            <li class="awr">Resources reported for PL/SQL code includes the resources used by all SQL     statements called by the code. </li>
            <li class="awr">%Total - User I/O Time as a percentage of Total User I/O Wait time </li>
            <li class="awr">%CPU   - CPU Time      as a percentage of Elapsed Time </li>
            <li class="awr">%IO    - User I/O Time as a percentage of Elapsed Time</li>
            <li class="awr">Captured SQL account for   54.9% of Total User I/O Wait Time (s):               0</li>
            <li class="awr">Captured PL/SQL account for   51.3% of Total User I/O Wait Time (s):               0</li>
        </ul>
        <table border="0" class="tdiff" summary="This table displays top SQL by user I/O time">
            <tr>
                <th class="awrbg" scope="col">User I/O Time (s)</th>
                <th class="awrbg" scope="col">Executions </th>
                <th class="awrbg" scope="col">UIO per  Exec (s)</th>
                <th class="awrbg" scope="col">%Total</th>
                <th class="awrbg" scope="col">Elapsed  Time (s)</th>
                <th class="awrbg" scope="col">%CPU</th>
                <th class="awrbg" scope="col">%IO</th>
                <th class="awrbg" scope="col">SQL Id</th>
                <th class="awrbg" scope="col">SQL Module</th>
                <th class="awrbg" scope="col">SQL Text</th>
            </tr>
            <tr>
                <td align="right" class='awrc'>0.08</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" class='awrc'>0.08</td>
                <td align="right" class='awrc'>17.14</td>
                <td align="right" class='awrc'>0.37</td>
                <td align="right" class='awrc'>73.86</td>
                <td align="right" class='awrc'>20.94</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#a95n8p4vpxmps">a95n8p4vpxmps</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>begin prvt_hdm.execute_slave_a...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>0.08</td>
                <td align="right" class='awrnc'>1</td>
                <td align="right" class='awrnc'>0.08</td>
                <td align="right" class='awrnc'>17.13</td>
                <td align="right" class='awrnc'>0.11</td>
                <td align="right" class='awrnc'>47.34</td>
                <td align="right" class='awrnc'>67.99</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#bvv2ffv48yq76">bvv2ffv48yq76</a>
                </td>
                <td class='awrnc'>DBMS_SCHEDULER
</td>
                <td class='awrnc'>DECLARE job BINARY_INTEGER := ...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>0.08</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" class='awrc'>0.08</td>
                <td align="right" class='awrc'>17.07</td>
                <td align="right" class='awrc'>0.35</td>
                <td align="right" class='awrc'>75.76</td>
                <td align="right" class='awrc'>21.62</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#drktaf71uygnb">drktaf71uygnb</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>BEGIN sys.prvt_hdm.auto_execut...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>0.04</td>
                <td align="right" class='awrnc'>10</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>9.59</td>
                <td align="right" class='awrnc'>0.04</td>
                <td align="right" class='awrnc'>36.48</td>
                <td align="right" class='awrnc'>96.12</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#03guhbfpak0w7">03guhbfpak0w7</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>select /*+ index(idl_ub1$ i_id...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>0.03</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" class='awrc'>0.03</td>
                <td align="right" class='awrc'>5.63</td>
                <td align="right" class='awrc'>0.03</td>
                <td align="right" class='awrc'>46.25</td>
                <td align="right" class='awrc'>72.58</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#c9059z5ksrf1x">c9059z5ksrf1x</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>insert into wrh$_latch (dbid, ...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>0.02</td>
                <td align="right" class='awrnc'>24</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>4.93</td>
                <td align="right" class='awrnc'>0.03</td>
                <td align="right" class='awrnc'>64.34</td>
                <td align="right" class='awrnc'>80.11</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#3un99a0zwp4vd">3un99a0zwp4vd</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>select owner#, name, namespace...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>0.02</td>
                <td align="right" class='awrc'>2</td>
                <td align="right" class='awrc'>0.01</td>
                <td align="right" class='awrc'>4.53</td>
                <td align="right" class='awrc'>0.02</td>
                <td align="right" class='awrc'>14.45</td>
                <td align="right" class='awrc'>87.22</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#59bzmywfuhpdd">59bzmywfuhpdd</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>insert into syn$(obj#, node, o...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>0.02</td>
                <td align="right" class='awrnc'>1</td>
                <td align="right" class='awrnc'>0.02</td>
                <td align="right" class='awrnc'>4.29</td>
                <td align="right" class='awrnc'>0.02</td>
                <td align="right" class='awrnc'>23.05</td>
                <td align="right" class='awrnc'>77.22</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#6dnx0v6dtg4xj">6dnx0v6dtg4xj</a>
                </td>
                <td class='awrnc'>SQL*Plus
</td>
                <td class='awrnc'>select * from empTest</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>0.02</td>
                <td align="right" class='awrc'>4</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>4.29</td>
                <td align="right" class='awrc'>0.02</td>
                <td align="right" class='awrc'>27.59</td>
                <td align="right" class='awrc'>89.37</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#dbvj6jc977hqh">dbvj6jc977hqh</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>insert /* QOSD */ into exp_hea...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>0.02</td>
                <td align="right" class='awrnc'>11</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>3.83</td>
                <td align="right" class='awrnc'>0.02</td>
                <td align="right" class='awrnc'>7.32</td>
                <td align="right" class='awrnc'>91.89</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#9wncfacx0nj9h">9wncfacx0nj9h</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>insert into smon_scn_time (thr...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>0.01</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" class='awrc'>0.01</td>
                <td align="right" class='awrc'>3.22</td>
                <td align="right" class='awrc'>0.02</td>
                <td align="right" class='awrc'>37.77</td>
                <td align="right" class='awrc'>63.25</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#42wvnhv3f6tj3">42wvnhv3f6tj3</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>insert into wrh$_sysmetric_his...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>0.01</td>
                <td align="right" class='awrnc'>38</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>3.11</td>
                <td align="right" class='awrnc'>0.02</td>
                <td align="right" class='awrnc'>226.02</td>
                <td align="right" class='awrnc'>88.30</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#2sxqgx5hx76qr">2sxqgx5hx76qr</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>select /*+ rule */ bucket, end...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>0.01</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" class='awrc'>0.01</td>
                <td align="right" class='awrc'>2.84</td>
                <td align="right" class='awrc'>0.04</td>
                <td align="right" class='awrc'>55.26</td>
                <td align="right" class='awrc'>35.67</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#bjck50zs3nc95">bjck50zs3nc95</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>insert into WRH$_SYSSTAT (dbid...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>0.01</td>
                <td align="right" class='awrnc'>24</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>2.74</td>
                <td align="right" class='awrnc'>0.01</td>
                <td align="right" class='awrnc'>34.46</td>
                <td align="right" class='awrnc'>88.81</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#8swypbbr0m372">8swypbbr0m372</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>select order#, columns, types ...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>0.01</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" class='awrc'>0.01</td>
                <td align="right" class='awrc'>1.87</td>
                <td align="right" class='awrc'>0.01</td>
                <td align="right" class='awrc'>91.38</td>
                <td align="right" class='awrc'>60.98</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#7cv2t2gpf2zkj">7cv2t2gpf2zkj</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>insert into wrh$_con_sys_time_...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>0.01</td>
                <td align="right" class='awrnc'>1</td>
                <td align="right" class='awrnc'>0.01</td>
                <td align="right" class='awrnc'>1.48</td>
                <td align="right" class='awrnc'>0.03</td>
                <td align="right" class='awrnc'>79.75</td>
                <td align="right" class='awrnc'>25.15</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#djpp498nvsryc">djpp498nvsryc</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>insert into wrh$_parameter (db...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>1.10</td>
                <td align="right" class='awrc'>0.02</td>
                <td align="right" class='awrc'>76.84</td>
                <td align="right" class='awrc'>26.49</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#45bv8pz1znkhr">45bv8pz1znkhr</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>UPDATE WRI$_ADV_RECOMMENDATION...</td>
            </tr>
        </table>
        <p/>
        <hr align="left" width="20%"/>
        <p/>
        <a class="awr" href="#22">Back to SQL Statistics</a>
        <br/>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <a class="awr" name="600"></a>
        <h3 class="awr">SQL ordered by Gets</h3>
        <ul>
            <li class="awr">Resources reported for PL/SQL code includes the resources used by all SQL     statements called by the code. </li>
            <li class="awr">%Total - Buffer Gets   as a percentage of Total Buffer Gets </li>
            <li class="awr">%CPU   - CPU Time      as a percentage of Elapsed Time </li>
            <li class="awr">%IO    - User I/O Time as a percentage of Elapsed Time</li>
            <li class="awr">Total Buffer Gets:          36,000</li>
            <li class="awr">Captured SQL account for   43.0% of Total</li>
        </ul>
        <table border="0" class="tdiff" summary="This table displays top SQL by buffer gets">
            <tr>
                <th class="awrbg" scope="col">Buffer Gets </th>
                <th class="awrbg" scope="col">Executions</th>
                <th class="awrbg" scope="col">Gets     per Exec  </th>
                <th class="awrbg" scope="col">%Total</th>
                <th class="awrbg" scope="col">Elapsed  Time (s)</th>
                <th class="awrbg" scope="col">%CPU</th>
                <th class="awrbg" scope="col">%IO</th>
                <th class="awrbg" scope="col">SQL Id</th>
                <th class="awrbg" scope="col">SQL Module</th>
                <th class="awrbg" scope="col">SQL Text</th>
            </tr>
            <tr>
                <td align="right" class='awrc'>3,491</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" class='awrc'>3,491.00</td>
                <td align="right" class='awrc'>9.70</td>
                <td align="right" class='awrc'>0.37</td>
                <td class='awrc'>73.9</td>
                <td class='awrc'>20.9</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#a95n8p4vpxmps">a95n8p4vpxmps</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>begin prvt_hdm.execute_slave_a...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>3,481</td>
                <td align="right" class='awrnc'>1</td>
                <td align="right" class='awrnc'>3,481.00</td>
                <td align="right" class='awrnc'>9.67</td>
                <td align="right" class='awrnc'>0.35</td>
                <td class='awrnc'>75.8</td>
                <td class='awrnc'>21.6</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#drktaf71uygnb">drktaf71uygnb</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>BEGIN sys.prvt_hdm.auto_execut...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>3,371</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" class='awrc'>3,371.00</td>
                <td align="right" class='awrc'>9.36</td>
                <td align="right" class='awrc'>0.04</td>
                <td class='awrc'>55.3</td>
                <td class='awrc'>35.7</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#bjck50zs3nc95">bjck50zs3nc95</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>insert into WRH$_SYSSTAT (dbid...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>2,118</td>
                <td align="right" class='awrnc'>6</td>
                <td align="right" class='awrnc'>353.00</td>
                <td align="right" class='awrnc'>5.88</td>
                <td align="right" class='awrnc'>0.03</td>
                <td class='awrnc'>13.5</td>
                <td class='awrnc'>0</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#9x2prazfz86dz">9x2prazfz86dz</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>select s.file#, s.block#, s.t...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>1,398</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" class='awrc'>1,398.00</td>
                <td align="right" class='awrc'>3.88</td>
                <td align="right" class='awrc'>0.03</td>
                <td class='awrc'>46.3</td>
                <td class='awrc'>72.6</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#c9059z5ksrf1x">c9059z5ksrf1x</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>insert into wrh$_latch (dbid, ...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>1,097</td>
                <td align="right" class='awrnc'>1</td>
                <td align="right" class='awrnc'>1,097.00</td>
                <td align="right" class='awrnc'>3.05</td>
                <td align="right" class='awrnc'>0.11</td>
                <td class='awrnc'>47.3</td>
                <td class='awrnc'>68</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#bvv2ffv48yq76">bvv2ffv48yq76</a>
                </td>
                <td class='awrnc'>DBMS_SCHEDULER
</td>
                <td class='awrnc'>DECLARE job BINARY_INTEGER := ...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>1,096</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" class='awrc'>1,096.00</td>
                <td align="right" class='awrc'>3.04</td>
                <td align="right" class='awrc'>0.02</td>
                <td class='awrc'>37.8</td>
                <td class='awrc'>63.2</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#42wvnhv3f6tj3">42wvnhv3f6tj3</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>insert into wrh$_sysmetric_his...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>1,045</td>
                <td align="right" class='awrnc'>172</td>
                <td align="right" class='awrnc'>6.08</td>
                <td align="right" class='awrnc'>2.90</td>
                <td align="right" class='awrnc'>0.11</td>
                <td class='awrnc'>22</td>
                <td class='awrnc'>.3</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#3dbzmtf9ahvzt">3dbzmtf9ahvzt</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>merge /* KSXM:OPTIM_DML_INF */...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>717</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" class='awrc'>717.00</td>
                <td align="right" class='awrc'>1.99</td>
                <td align="right" class='awrc'>0.03</td>
                <td class='awrc'>79.7</td>
                <td class='awrc'>25.1</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#djpp498nvsryc">djpp498nvsryc</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>insert into wrh$_parameter (db...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>519</td>
                <td align="right" class='awrnc'>113</td>
                <td align="right" class='awrnc'>4.59</td>
                <td align="right" class='awrnc'>1.44</td>
                <td align="right" class='awrnc'>0.01</td>
                <td class='awrnc'>58.4</td>
                <td class='awrnc'>0</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#f7xnvp44nukp7">f7xnvp44nukp7</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>insert into wrm$_snapshot_deta...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>498</td>
                <td align="right" class='awrc'>148</td>
                <td align="right" class='awrc'>3.36</td>
                <td align="right" class='awrc'>1.38</td>
                <td align="right" class='awrc'>0.01</td>
                <td class='awrc'>39.1</td>
                <td class='awrc'>0</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#f3ww8rgva3hrs">f3ww8rgva3hrs</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>update /* KSXM:FLUSH COL */ sy...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>488</td>
                <td align="right" class='awrnc'>24</td>
                <td align="right" class='awrnc'>20.33</td>
                <td align="right" class='awrnc'>1.36</td>
                <td align="right" class='awrnc'>0.03</td>
                <td class='awrnc'>64.3</td>
                <td class='awrnc'>80.1</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#3un99a0zwp4vd">3un99a0zwp4vd</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>select owner#, name, namespace...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>438</td>
                <td align="right" class='awrc'>24</td>
                <td align="right" class='awrc'>18.25</td>
                <td align="right" class='awrc'>1.22</td>
                <td align="right" class='awrc'>0.01</td>
                <td class='awrc'>34.5</td>
                <td class='awrc'>88.8</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#8swypbbr0m372">8swypbbr0m372</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>select order#, columns, types ...</td>
            </tr>
        </table>
        <p/>
        <hr align="left" width="20%"/>
        <p/>
        <a class="awr" href="#22">Back to SQL Statistics</a>
        <br/>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <a class="awr" name="700"></a>
        <h3 class="awr">SQL ordered by Reads</h3>
        <ul>
            <li class="awr">%Total - Physical Reads as a percentage of Total Disk Reads </li>
            <li class="awr">%CPU   - CPU Time      as a percentage of Elapsed Time </li>
            <li class="awr">%IO    - User I/O Time as a percentage of Elapsed Time</li>
            <li class="awr">Total Disk Reads:             779</li>
            <li class="awr">Captured SQL account for   54.3% of Total</li>
        </ul>
        <table border="0" class="tdiff" summary="This table displays top SQL by physical reads">
            <tr>
                <th class="awrbg" scope="col">Physical Reads</th>
                <th class="awrbg" scope="col">Executions</th>
                <th class="awrbg" scope="col">Reads     per Exec  </th>
                <th class="awrbg" scope="col">%Total</th>
                <th class="awrbg" scope="col">Elapsed  Time (s)</th>
                <th class="awrbg" scope="col">%CPU</th>
                <th class="awrbg" scope="col">%IO</th>
                <th class="awrbg" scope="col">SQL Id</th>
                <th class="awrbg" scope="col">SQL Module</th>
                <th class="awrbg" scope="col">SQL Text</th>
            </tr>
            <tr>
                <td align="right" class='awrc'>122</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" class='awrc'>122.00</td>
                <td align="right" class='awrc'>15.66</td>
                <td align="right" class='awrc'>0.37</td>
                <td align="right" class='awrc'>73.86</td>
                <td align="right" class='awrc'>20.94</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#a95n8p4vpxmps">a95n8p4vpxmps</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>begin prvt_hdm.execute_slave_a...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>122</td>
                <td align="right" class='awrnc'>1</td>
                <td align="right" class='awrnc'>122.00</td>
                <td align="right" class='awrnc'>15.66</td>
                <td align="right" class='awrnc'>0.35</td>
                <td align="right" class='awrnc'>75.76</td>
                <td align="right" class='awrnc'>21.62</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#drktaf71uygnb">drktaf71uygnb</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>BEGIN sys.prvt_hdm.auto_execut...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>102</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" class='awrc'>102.00</td>
                <td align="right" class='awrc'>13.09</td>
                <td align="right" class='awrc'>0.03</td>
                <td align="right" class='awrc'>46.25</td>
                <td align="right" class='awrc'>72.58</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#c9059z5ksrf1x">c9059z5ksrf1x</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>insert into wrh$_latch (dbid, ...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>74</td>
                <td align="right" class='awrnc'>1</td>
                <td align="right" class='awrnc'>74.00</td>
                <td align="right" class='awrnc'>9.50</td>
                <td align="right" class='awrnc'>0.11</td>
                <td align="right" class='awrnc'>47.34</td>
                <td align="right" class='awrnc'>67.99</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#bvv2ffv48yq76">bvv2ffv48yq76</a>
                </td>
                <td class='awrnc'>DBMS_SCHEDULER
</td>
                <td class='awrnc'>DECLARE job BINARY_INTEGER := ...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>64</td>
                <td align="right" class='awrc'>10</td>
                <td align="right" class='awrc'>6.40</td>
                <td align="right" class='awrc'>8.22</td>
                <td align="right" class='awrc'>0.04</td>
                <td align="right" class='awrc'>36.48</td>
                <td align="right" class='awrc'>96.12</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#03guhbfpak0w7">03guhbfpak0w7</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>select /*+ index(idl_ub1$ i_id...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>56</td>
                <td align="right" class='awrnc'>1</td>
                <td align="right" class='awrnc'>56.00</td>
                <td align="right" class='awrnc'>7.19</td>
                <td align="right" class='awrnc'>0.04</td>
                <td align="right" class='awrnc'>55.26</td>
                <td align="right" class='awrnc'>35.67</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#bjck50zs3nc95">bjck50zs3nc95</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>insert into WRH$_SYSSTAT (dbid...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>48</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" class='awrc'>48.00</td>
                <td align="right" class='awrc'>6.16</td>
                <td align="right" class='awrc'>0.02</td>
                <td align="right" class='awrc'>37.77</td>
                <td align="right" class='awrc'>63.25</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#42wvnhv3f6tj3">42wvnhv3f6tj3</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>insert into wrh$_sysmetric_his...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>25</td>
                <td align="right" class='awrnc'>38</td>
                <td align="right" class='awrnc'>0.66</td>
                <td align="right" class='awrnc'>3.21</td>
                <td align="right" class='awrnc'>0.02</td>
                <td align="right" class='awrnc'>226.02</td>
                <td align="right" class='awrnc'>88.30</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#2sxqgx5hx76qr">2sxqgx5hx76qr</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>select /*+ rule */ bucket, end...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>24</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" class='awrc'>24.00</td>
                <td align="right" class='awrc'>3.08</td>
                <td align="right" class='awrc'>0.01</td>
                <td align="right" class='awrc'>238.38</td>
                <td align="right" class='awrc'>7.08</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#9gumgzs3rf5cw">9gumgzs3rf5cw</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>insert into WRH$_EVENT_HISTOGR...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>24</td>
                <td align="right" class='awrnc'>1</td>
                <td align="right" class='awrnc'>24.00</td>
                <td align="right" class='awrnc'>3.08</td>
                <td align="right" class='awrnc'>0.03</td>
                <td align="right" class='awrnc'>79.75</td>
                <td align="right" class='awrnc'>25.15</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#djpp498nvsryc">djpp498nvsryc</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>insert into wrh$_parameter (db...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>17</td>
                <td align="right" class='awrc'>24</td>
                <td align="right" class='awrc'>0.71</td>
                <td align="right" class='awrc'>2.18</td>
                <td align="right" class='awrc'>0.03</td>
                <td align="right" class='awrc'>64.34</td>
                <td align="right" class='awrc'>80.11</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#3un99a0zwp4vd">3un99a0zwp4vd</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>select owner#, name, namespace...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>13</td>
                <td align="right" class='awrnc'>1</td>
                <td align="right" class='awrnc'>13.00</td>
                <td align="right" class='awrnc'>1.67</td>
                <td align="right" class='awrnc'>0.01</td>
                <td align="right" class='awrnc'>91.38</td>
                <td align="right" class='awrnc'>60.98</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#7cv2t2gpf2zkj">7cv2t2gpf2zkj</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>insert into wrh$_con_sys_time_...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>11</td>
                <td align="right" class='awrc'>24</td>
                <td align="right" class='awrc'>0.46</td>
                <td align="right" class='awrc'>1.41</td>
                <td align="right" class='awrc'>0.01</td>
                <td align="right" class='awrc'>34.46</td>
                <td align="right" class='awrc'>88.81</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#8swypbbr0m372">8swypbbr0m372</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>select order#, columns, types ...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>10</td>
                <td align="right" class='awrnc'>1</td>
                <td align="right" class='awrnc'>10.00</td>
                <td align="right" class='awrnc'>1.28</td>
                <td align="right" class='awrnc'>0.02</td>
                <td align="right" class='awrnc'>76.84</td>
                <td align="right" class='awrnc'>26.49</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#45bv8pz1znkhr">45bv8pz1znkhr</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>UPDATE WRI$_ADV_RECOMMENDATION...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>8</td>
                <td align="right" class='awrc'>172</td>
                <td align="right" class='awrc'>0.05</td>
                <td align="right" class='awrc'>1.03</td>
                <td align="right" class='awrc'>0.11</td>
                <td align="right" class='awrc'>21.96</td>
                <td align="right" class='awrc'>0.27</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#3dbzmtf9ahvzt">3dbzmtf9ahvzt</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>merge /* KSXM:OPTIM_DML_INF */...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>8</td>
                <td align="right" class='awrnc'>11</td>
                <td align="right" class='awrnc'>0.73</td>
                <td align="right" class='awrnc'>1.03</td>
                <td align="right" class='awrnc'>0.02</td>
                <td align="right" class='awrnc'>7.32</td>
                <td align="right" class='awrnc'>91.89</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#9wncfacx0nj9h">9wncfacx0nj9h</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>insert into smon_scn_time (thr...</td>
            </tr>
        </table>
        <p/>
        <hr align="left" width="20%"/>
        <p/>
        <a class="awr" href="#22">Back to SQL Statistics</a>
        <br/>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <a class="awr" name="740"></a>
        <h3 class="awr">SQL ordered by Physical Reads (UnOptimized)</h3>
        <ul>
            <li class="awr">UnOptimized Read Reqs = Physical Read Reqs -       (Optimized Read Reqs - Cell Flash Cache Read Hits for Controlfile) </li>
            <li class="awr">%Opt   - Optimized Reads as percentage of SQL Read Requests </li>
            <li class="awr">%Total - UnOptimized Read Reqs as a percentage of Total UnOptimized Read Reqs</li>
            <li class="awr">Total Physical Read Requests:             305</li>
            <li class="awr">Captured SQL account for   88.2% of Total</li>
            <li class="awr">Total UnOptimized Read Requests:             305</li>
            <li class="awr">Captured SQL account for   88.2% of Total</li>
            <li class="awr">Total Optimized Read Requests:               1</li>
            <li class="awr">Captured SQL account for    0.0% of Total</li>
        </ul>
        <table border="0" class="tdiff" summary="This table displays top SQL by unoptimized read requests">
            <tr>
                <th class="awrbg" scope="col">UnOptimized Read Reqs</th>
                <th class="awrbg" scope="col">Physical  Read Reqs</th>
                <th class="awrbg" scope="col">Executions</th>
                <th class="awrbg" scope="col">UnOptimized Reqs per Exec</th>
                <th class="awrbg" scope="col">%Opt</th>
                <th class="awrbg" scope="col">%Total</th>
                <th class="awrbg" scope="col">SQL Id</th>
                <th class="awrbg" scope="col">SQL Module</th>
                <th class="awrbg" scope="col">SQL Text</th>
            </tr>
            <tr>
                <td align="right" class='awrc'>118</td>
                <td align="right" class='awrc'>118</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" class='awrc'>118.00</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>38.69</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#a95n8p4vpxmps">a95n8p4vpxmps</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>begin prvt_hdm.execute_slave_a...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>118</td>
                <td align="right" class='awrnc'>118</td>
                <td align="right" class='awrnc'>1</td>
                <td align="right" class='awrnc'>118.00</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>38.69</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#drktaf71uygnb">drktaf71uygnb</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>BEGIN sys.prvt_hdm.auto_execut...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>81</td>
                <td align="right" class='awrc'>81</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" class='awrc'>81.00</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>26.56</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#c9059z5ksrf1x">c9059z5ksrf1x</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>insert into wrh$_latch (dbid, ...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>74</td>
                <td align="right" class='awrnc'>74</td>
                <td align="right" class='awrnc'>1</td>
                <td align="right" class='awrnc'>74.00</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>24.26</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#bvv2ffv48yq76">bvv2ffv48yq76</a>
                </td>
                <td class='awrnc'>DBMS_SCHEDULER
</td>
                <td class='awrnc'>DECLARE job BINARY_INTEGER := ...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>64</td>
                <td align="right" class='awrc'>64</td>
                <td align="right" class='awrc'>10</td>
                <td align="right" class='awrc'>6.40</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>20.98</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#03guhbfpak0w7">03guhbfpak0w7</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>select /*+ index(idl_ub1$ i_id...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>56</td>
                <td align="right" class='awrnc'>56</td>
                <td align="right" class='awrnc'>4</td>
                <td align="right" class='awrnc'>14.00</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>18.36</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#1fvsn5j51ugz3">1fvsn5j51ugz3</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>begin dbms_rcvman.resetAll; e...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>28</td>
                <td align="right" class='awrc'>28</td>
                <td align="right" class='awrc'>120</td>
                <td align="right" class='awrc'>0.23</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>9.18</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#49s332uhbnsma">49s332uhbnsma</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>declare vsn varchar2(20); beg...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>25</td>
                <td align="right" class='awrnc'>25</td>
                <td align="right" class='awrnc'>38</td>
                <td align="right" class='awrnc'>0.66</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>8.20</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#2sxqgx5hx76qr">2sxqgx5hx76qr</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>select /*+ rule */ bucket, end...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>17</td>
                <td align="right" class='awrc'>17</td>
                <td align="right" class='awrc'>24</td>
                <td align="right" class='awrc'>0.71</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>5.57</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#3un99a0zwp4vd">3un99a0zwp4vd</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>select owner#, name, namespace...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>17</td>
                <td align="right" class='awrnc'>17</td>
                <td align="right" class='awrnc'>1</td>
                <td align="right" class='awrnc'>17.00</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>5.57</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#djpp498nvsryc">djpp498nvsryc</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>insert into wrh$_parameter (db...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>14</td>
                <td align="right" class='awrc'>14</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" class='awrc'>14.00</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>4.59</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#bjck50zs3nc95">bjck50zs3nc95</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>insert into WRH$_SYSSTAT (dbid...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>12</td>
                <td align="right" class='awrnc'>12</td>
                <td align="right" class='awrnc'>4</td>
                <td align="right" class='awrnc'>3.00</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>3.93</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#28bgqbzpa87xf">28bgqbzpa87xf</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>declare policy varchar2(512);...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>11</td>
                <td align="right" class='awrc'>11</td>
                <td align="right" class='awrc'>24</td>
                <td align="right" class='awrc'>0.46</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>3.61</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#8swypbbr0m372">8swypbbr0m372</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>select order#, columns, types ...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>10</td>
                <td align="right" class='awrnc'>10</td>
                <td align="right" class='awrnc'>1</td>
                <td align="right" class='awrnc'>10.00</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>3.28</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#45bv8pz1znkhr">45bv8pz1znkhr</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>UPDATE WRI$_ADV_RECOMMENDATION...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>10</td>
                <td align="right" class='awrc'>10</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" class='awrc'>10.00</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>3.28</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#9gumgzs3rf5cw">9gumgzs3rf5cw</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>insert into WRH$_EVENT_HISTOGR...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>6</td>
                <td align="right" class='awrnc'>6</td>
                <td align="right" class='awrnc'>1</td>
                <td align="right" class='awrnc'>6.00</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>1.97</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#7cv2t2gpf2zkj">7cv2t2gpf2zkj</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>insert into wrh$_con_sys_time_...</td>
            </tr>
        </table>
        <p/>
        <hr align="left" width="20%"/>
        <p/>
        <a class="awr" href="#22">Back to SQL Statistics</a>
        <br/>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <a class="awr" name="800"></a>
        <h3 class="awr">SQL ordered by Executions</h3>
        <ul>
            <li class="awr">%CPU   - CPU Time      as a percentage of Elapsed Time </li>
            <li class="awr">%IO    - User I/O Time as a percentage of Elapsed Time</li>
            <li class="awr">Total Executions:           3,522</li>
            <li class="awr">Captured SQL account for   44.9% of Total</li>
        </ul>
        <table border="0" class="tdiff" summary="This table displays top SQL by number of executions">
            <tr>
                <th class="awrbg" scope="col">Executions </th>
                <th class="awrbg" scope="col">Rows Processed</th>
                <th class="awrbg" scope="col">Rows per Exec</th>
                <th class="awrbg" scope="col">Elapsed  Time (s)</th>
                <th class="awrbg" scope="col">%CPU</th>
                <th class="awrbg" scope="col">%IO</th>
                <th class="awrbg" scope="col">SQL Id</th>
                <th class="awrbg" scope="col">SQL Module</th>
                <th class="awrbg" scope="col">SQL Text</th>
            </tr>
            <tr>
                <td align="right" class='awrc'>172</td>
                <td align="right" class='awrc'>172</td>
                <td align="right" class='awrc'>1.00</td>
                <td align="right" class='awrc'>0.11</td>
                <td class='awrc'>22</td>
                <td class='awrc'>.3</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#3dbzmtf9ahvzt">3dbzmtf9ahvzt</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>merge /* KSXM:OPTIM_DML_INF */...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>148</td>
                <td align="right" class='awrnc'>148</td>
                <td align="right" class='awrnc'>1.00</td>
                <td align="right" class='awrnc'>0.01</td>
                <td class='awrnc'>34.5</td>
                <td class='awrnc'>0</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#1rpgk59t8pvs6">1rpgk59t8pvs6</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>begin dbms_output.get_line(:l...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>148</td>
                <td align="right" class='awrc'>148</td>
                <td align="right" class='awrc'>1.00</td>
                <td align="right" class='awrc'>0.01</td>
                <td class='awrc'>39.1</td>
                <td class='awrc'>0</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#f3ww8rgva3hrs">f3ww8rgva3hrs</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>update /* KSXM:FLUSH COL */ sy...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>120</td>
                <td align="right" class='awrnc'>120</td>
                <td align="right" class='awrnc'>1.00</td>
                <td align="right" class='awrnc'>1.96</td>
                <td class='awrnc'>12.5</td>
                <td class='awrnc'>0</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#49s332uhbnsma">49s332uhbnsma</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>declare vsn varchar2(20); beg...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>113</td>
                <td align="right" class='awrc'>113</td>
                <td align="right" class='awrc'>1.00</td>
                <td align="right" class='awrc'>0.01</td>
                <td class='awrc'>58.4</td>
                <td class='awrc'>0</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#f7xnvp44nukp7">f7xnvp44nukp7</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>insert into wrm$_snapshot_deta...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>108</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>0.03</td>
                <td class='awrnc'>73.6</td>
                <td class='awrnc'>0</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#5yv7yvjgjxugg">5yv7yvjgjxugg</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>select TIME_WAITED_MICRO from ...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>108</td>
                <td align="right" class='awrc'>1,944</td>
                <td align="right" class='awrc'>18.00</td>
                <td align="right" class='awrc'>0.03</td>
                <td class='awrc'>59.7</td>
                <td class='awrc'>0</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#772s25v1y0x8k">772s25v1y0x8k</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>select shared_pool_size_for_es...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>108</td>
                <td align="right" class='awrnc'>2,160</td>
                <td align="right" class='awrnc'>20.00</td>
                <td align="right" class='awrnc'>0.05</td>
                <td class='awrnc'>34.1</td>
                <td class='awrnc'>0</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#aykvshm7zsabd">aykvshm7zsabd</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>select size_for_estimate, size...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>108</td>
                <td align="right" class='awrc'>108</td>
                <td align="right" class='awrc'>1.00</td>
                <td align="right" class='awrc'>0.01</td>
                <td class='awrc'>87.4</td>
                <td class='awrc'>0</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#gjaap3w3qbf8c">gjaap3w3qbf8c</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>select count(*) from ilmobj$ w...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>59</td>
                <td align="right" class='awrnc'>53</td>
                <td align="right" class='awrnc'>0.90</td>
                <td align="right" class='awrnc'>0.01</td>
                <td class='awrnc'>58.2</td>
                <td class='awrnc'>55</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#acmvv4fhdc9zh">acmvv4fhdc9zh</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>select obj#, type#, ctime, mti...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>54</td>
                <td align="right" class='awrc'>54</td>
                <td align="right" class='awrc'>1.00</td>
                <td align="right" class='awrc'>0.00</td>
                <td class='awrc'>11.9</td>
                <td class='awrc'>0</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#7am4w4pp3nwtm">7am4w4pp3nwtm</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>select count(*) from undo$</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>54</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>0.00</td>
                <td class='awrnc'>65.4</td>
                <td class='awrnc'>0</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#c9umxngkc3byq">c9umxngkc3byq</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>select sql_id, sql_exec_id, db...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>54</td>
                <td align="right" class='awrc'>54</td>
                <td align="right" class='awrc'>1.00</td>
                <td align="right" class='awrc'>0.01</td>
                <td class='awrc'>80</td>
                <td class='awrc'>0</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#cgtc5gb7c4g07">cgtc5gb7c4g07</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>select dbid, status_flag from ...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>38</td>
                <td align="right" class='awrnc'>396</td>
                <td align="right" class='awrnc'>10.42</td>
                <td align="right" class='awrnc'>0.02</td>
                <td class='awrnc'>226</td>
                <td class='awrnc'>88.3</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#2sxqgx5hx76qr">2sxqgx5hx76qr</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>select /*+ rule */ bucket, end...</td>
            </tr>
        </table>
        <p/>
        <hr align="left" width="20%"/>
        <p/>
        <a class="awr" href="#22">Back to SQL Statistics</a>
        <br/>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <a class="awr" name="900"></a>
        <h3 class="awr">SQL ordered by Parse Calls</h3>
        <ul>
            <li class="awr">Total Parse Calls:           2,215</li>
            <li class="awr">Captured SQL account for   49.2% of Total</li>
        </ul>
        <table border="0" class="tdiff" summary="This table displays top SQL by number of parse calls">
            <tr>
                <th class="awrbg" scope="col">Parse Calls</th>
                <th class="awrbg" scope="col">Executions </th>
                <th class="awrbg" scope="col">% Total Parses</th>
                <th class="awrbg" scope="col">SQL Id</th>
                <th class="awrbg" scope="col">SQL Module</th>
                <th class="awrbg" scope="col">SQL Text</th>
            </tr>
            <tr>
                <td align="right" class='awrc'>172</td>
                <td align="right" class='awrc'>172</td>
                <td align="right" class='awrc'>7.77</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#3dbzmtf9ahvzt">3dbzmtf9ahvzt</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>merge /* KSXM:OPTIM_DML_INF */...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>148</td>
                <td align="right" class='awrnc'>148</td>
                <td align="right" class='awrnc'>6.68</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#1rpgk59t8pvs6">1rpgk59t8pvs6</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>begin dbms_output.get_line(:l...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>120</td>
                <td align="right" class='awrc'>120</td>
                <td align="right" class='awrc'>5.42</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#49s332uhbnsma">49s332uhbnsma</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>declare vsn varchar2(20); beg...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>113</td>
                <td align="right" class='awrnc'>113</td>
                <td align="right" class='awrnc'>5.10</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#f7xnvp44nukp7">f7xnvp44nukp7</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>insert into wrm$_snapshot_deta...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>108</td>
                <td align="right" class='awrc'>108</td>
                <td align="right" class='awrc'>4.88</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#gjaap3w3qbf8c">gjaap3w3qbf8c</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>select count(*) from ilmobj$ w...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>54</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>2.44</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#3ms7w0c6ph91t">3ms7w0c6ph91t</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>insert /* KSXM:FLUSH COL */ in...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>54</td>
                <td align="right" class='awrc'>54</td>
                <td align="right" class='awrc'>2.44</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#7am4w4pp3nwtm">7am4w4pp3nwtm</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>select count(*) from undo$</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>54</td>
                <td align="right" class='awrnc'>54</td>
                <td align="right" class='awrnc'>2.44</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#c9umxngkc3byq">c9umxngkc3byq</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>select sql_id, sql_exec_id, db...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>54</td>
                <td align="right" class='awrc'>54</td>
                <td align="right" class='awrc'>2.44</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#cgtc5gb7c4g07">cgtc5gb7c4g07</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>select dbid, status_flag from ...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>54</td>
                <td align="right" class='awrnc'>148</td>
                <td align="right" class='awrnc'>2.44</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#f3ww8rgva3hrs">f3ww8rgva3hrs</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>update /* KSXM:FLUSH COL */ sy...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>30</td>
                <td align="right" class='awrc'>30</td>
                <td align="right" class='awrc'>1.35</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#grwydz59pu6mc">grwydz59pu6mc</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>select text from view$ where r...</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>24</td>
                <td align="right" class='awrnc'>24</td>
                <td align="right" class='awrnc'>1.08</td>
                <td scope="row" class='awrnc'>
                    <a class="awr" href="#3un99a0zwp4vd">3un99a0zwp4vd</a>
                </td>
                <td class='awrnc'>&#160;</td>
                <td class='awrnc'>select owner#, name, namespace...</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>24</td>
                <td align="right" class='awrc'>24</td>
                <td align="right" class='awrc'>1.08</td>
                <td scope="row" class='awrc'>
                    <a class="awr" href="#8swypbbr0m372">8swypbbr0m372</a>
                </td>
                <td class='awrc'>&#160;</td>
                <td class='awrc'>select order#, columns, types ...</td>
            </tr>
        </table>
        <p/>
        <hr align="left" width="20%"/>
        <p/>
        <a class="awr" href="#22">Back to SQL Statistics</a>
        <br/>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <a class="awr" name="1000"></a>
        <h3 class="awr">SQL ordered by Sharable Memory</h3>
        <p/>
        No data exists for this section of the report.
<p/>
        <a class="awr" href="#22">Back to SQL Statistics</a>
        <br/>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <a class="awr" name="1100"></a>
        <h3 class="awr">SQL ordered by Version Count</h3>
        <p/>
        No data exists for this section of the report.
<p/>
        <a class="awr" href="#22">Back to SQL Statistics</a>
        <br/>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <a class="awr" name="99997"></a>
        <p/>
        <h3 class="awr">Complete List of SQL Text</h3>
        <p/>
        <table border="0" class="tdiff" summary="This table displays the text of the SQL statements which have been
      referred to in the report">
            <tr>
                <th class="awrbg" scope="col">SQL Id</th>
                <th class="awrbg" scope="col">SQL Text</th>
            </tr>
            <tr>
                <td scope="row" class='awrc'>
                    <a class="awr" name="03guhbfpak0w7"></a>
                    03guhbfpak0w7
                </td>
                <td class='awrc'>
                    <pre_sqltext class="awr">select /*+ index(idl_ub1$ i_idl_ub11) */ piece#, length, piece from idl_ub1$ where obj#=:1 and part=:2 and version=:3 order by piece#</pre_sqltext>
                </td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>
                    <a class="awr" name="091fb1shwqyn8"></a>
                    091fb1shwqyn8
                </td>
                <td class='awrnc'>
                    <pre_sqltext class="awr">select o.owner#,  o.name,  o.namespace,  o.obj#,  d.d_timestamp,          nvl(d.property, 0),  o.type#,  o.subname,  d.d_attrs  from dependency$ d,  obj$ o   where d.p_obj#=:1  and   (d.p_timestamp=nvl(:2, d.p_timestamp) or d.property=2)  and   o.owner#=nvl(:3, o.owner#)  and   d.d_obj#=o.obj#  order by o.obj#</pre_sqltext>
                </td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>
                    <a class="awr" name="0t8r6zfvavaz5"></a>
                    0t8r6zfvavaz5
                </td>
                <td class='awrc'>
                    <pre_sqltext class="awr">insert into  wrh$_memory_target_advice  (dbid,  per_pdb,  con_dbid,  snap_id,  instance_number,     memory_size,  memory_size_factor,     estd_db_time,  estd_db_time_factor,  version ) select  :dbid,  0 per_pdb,   :srcdbid  con_dbid,   :snap_id,  :instance_number,     memory_size,  memory_size_factor,     estd_db_time,  estd_db_time_factor,  version FROM   v$memory_target_advice    memta  WHERE (1 = 1) </pre_sqltext>
                </td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>
                    <a class="awr" name="1fvsn5j51ugz3"></a>
                    1fvsn5j51ugz3
                </td>
                <td class='awrnc'>
                    <pre_sqltext class="awr">begin
         dbms_rcvman.resetAll;
      end;</pre_sqltext>
                </td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>
                    <a class="awr" name="1rpgk59t8pvs6"></a>
                    1rpgk59t8pvs6
                </td>
                <td class='awrc'>
                    <pre_sqltext class="awr">begin
         dbms_output.get_line(:line,  :status);
      end;</pre_sqltext>
                </td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>
                    <a class="awr" name="22356bkgsdcnh"></a>
                    22356bkgsdcnh
                </td>
                <td class='awrnc'>
                    <pre_sqltext class="awr">SELECT COUNT(*) FROM X$KSPPI A,  X$KSPPCV2 B WHERE A.INDX + 1 = KSPFTCTXPN AND KSPPINM = '_deferred_log_dest_is_valid' AND UPPER(KSPFTCTXVL)='TRUE'</pre_sqltext>
                </td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>
                    <a class="awr" name="27n0vbh39masa"></a>
                    27n0vbh39masa
                </td>
                <td class='awrc'>
                    <pre_sqltext class="awr">insert into  wrh$_sgastat  (dbid,  per_pdb,  con_dbid,  snap_id,  instance_number,  pool,  name,  bytes)  select distinct  :dbid,  0 per_pdb,   :srcdbid  con_dbid,   :snap_id,  :instance_number,  pool,  name,  bytes FROM     (select con_id,  pool,  name,  bytes,              100*(bytes) / (sum(bytes) over (partition by pool)) part_pct        from  v$sgastat      ) sgastat  WHERE (1 = 1)   and part_pct &gt;= 1      or pool is null      or name = 'free memory' or name = 'row cache' </pre_sqltext>
                </td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>
                    <a class="awr" name="28bgqbzpa87xf"></a>
                    28bgqbzpa87xf
                </td>
                <td class='awrnc'>
                    <pre_sqltext class="awr">declare
         policy        varchar2(512);
         alldest       number  := dbms_rcvman.FALSE#;
         rlgscn        number;
      begin
         if (:alldest &gt;0) then
            alldest := dbms_rcvman.TRUE#;
         end if;
         dbms_rcvman.setRecoveryDestFile(TRUE);
         dbms_rcvman.getRedoLogDeletionPolicy(policy  =&gt;policy);
         dbms_rcvman.setRedoLogDeletionPolicy(policy  =&gt;policy,
                                              alldest =&gt;alldest);
         if ((policy like '%APPLIED%' OR
              policy like '%SHIPPED%') AND
             policy not like '%BACKED UP%') then
            dbms_rcvman.getSCNForAppliedPolicy(
               minscn     =&gt;:applied_scn
              , rlgscn     =&gt;rlgscn);
         else
            :applied_scn := 0;
         end if;
      end;</pre_sqltext>
                </td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>
                    <a class="awr" name="2sxqgx5hx76qr"></a>
                    2sxqgx5hx76qr
                </td>
                <td class='awrc'>
                    <pre_sqltext class="awr">select /*+ rule */ bucket,  endpoint,  col#,  epvalue,  epvalue_raw,  ep_repeat_count,  endpoint_enc from histgrm$ where obj#=:1 and intcol#=:2 and row#=:3 order by bucket</pre_sqltext>
                </td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>
                    <a class="awr" name="31j925vg40xzr"></a>
                    31j925vg40xzr
                </td>
                <td class='awrnc'>
                    <pre_sqltext class="awr">SELECT status#,  last_execution
               FROM dba_advisor_tasks WHERE task_id = :task_num
              FOR UPDATE</pre_sqltext>
                </td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>
                    <a class="awr" name="3dbzmtf9ahvzt"></a>
                    3dbzmtf9ahvzt
                </td>
                <td class='awrc'>
                    <pre_sqltext class="awr">merge /* KSXM:OPTIM_DML_INF */  into sys.mon_mods_all$ m                   using dual                                                                 on (m.obj# = :objn and                                                         (:pobjn = 0 or                                                              m.obj# = :pobjn or                                                         m.obj# in (select obj#                                                                from tabpart$                                                              where bo# = :pobjn and obj# = :objn                                        union all                                                                  select obj#                                                                from tabcompart$                                                           where bo# = :pobjn and obj# = :objn                                        union all                                                                  select tsp.obj#                                                            from tabsubpart$ tsp,  tabcompart$ tcp                                      where tsp.pobj# = tcp.obj#                                                   and (tcp.bo# = :pobjn or tcp.obj# = :pobjn)                                and tsp.obj# = :objn)))                                  when matched then                                                            update                                                                     set inserts = decode(:reset,  1,  0,  inserts) + :ins,                             updates = decode(:reset,  1,  0,  updates) + :upd,                             deletes = decode(:reset,  1,  0,  deletes) + :del,                             flags =  decode(:reset,  1,  0,  flags - bitand(flags,  :flag)) + :flag,        drop_segments = decode(:reset,  1,  0,  drop_segments) + :dropseg,             timestamp = :time                                                    when NOT matched then                                                        insert (obj#,  inserts,  updates,  deletes,                                            timestamp,  flags,  drop_segments)                                   values (:objn,  :ins,  :upd,  :del,  :time,  :flag,  :dropseg)                   where :ins != 0 or :upd != 0 or :del != 0 or :flag != 0 or :dropseg !=0</pre_sqltext>
                </td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>
                    <a class="awr" name="3ms7w0c6ph91t"></a>
                    3ms7w0c6ph91t
                </td>
                <td class='awrnc'>
                    <pre_sqltext class="awr">insert /* KSXM:FLUSH COL */ into sys.col_usage$ (obj#,  intcol#,  equality_preds,  equijoin_preds,  nonequijoin_preds,  range_preds,  like_preds,  null_preds,  flags,  timestamp) values (   :objn,  :coln,    decode(bitand(:flag, 1), 0, 0, 1),    decode(bitand(:flag, 2), 0, 0, 1),    decode(bitand(:flag, 4), 0, 0, 1),    decode(bitand(:flag, 8), 0, 0, 1),    decode(bitand(:flag, 16), 0, 0, 1),    decode(bitand(:flag, 32), 0, 0, 1),    :flag,    :time)</pre_sqltext>
                </td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>
                    <a class="awr" name="3un99a0zwp4vd"></a>
                    3un99a0zwp4vd
                </td>
                <td class='awrc'>
                    <pre_sqltext class="awr">select owner#, name, namespace, remoteowner, linkname, p_timestamp, p_obj#,  nvl(property, 0), subname, type#, flags, d_attrs from dependency$ d,  obj$ o where d_obj#=:1 and p_obj#=obj#(+) order by order#</pre_sqltext>
                </td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>
                    <a class="awr" name="42wvnhv3f6tj3"></a>
                    42wvnhv3f6tj3
                </td>
                <td class='awrnc'>
                    <pre_sqltext class="awr">insert into  wrh$_sysmetric_history  (dbid,  per_pdb,  con_dbid,  snap_id,  instance_number,  begin_time,  end_time,  intsize,  group_id,  metric_id,  value)  select  :dbid,  0 per_pdb,   :srcdbid  con_dbid,   :snap_id,  :instance_number,  begtime,  endtime,  intsize_csec,       groupid,  metricid,  value  FROM   x$kewmdrmv   drmv  WHERE (1 = 1) </pre_sqltext>
                </td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>
                    <a class="awr" name="45bv8pz1znkhr"></a>
                    45bv8pz1znkhr
                </td>
                <td class='awrc'>
                    <pre_sqltext class="awr">UPDATE WRI$_ADV_RECOMMENDATIONS SET FILTERED = 'Y' WHERE TASK_ID = :B1 AND ID IN (SELECT REC_ID FROM (SELECT A.REC_ID AS REC_ID,  COUNT(*) AS TOTAL_CNT,  SUM(CASE WHEN A.FILTERED = 'Y' THEN 1 ELSE 0 END) AS FILT_CNT FROM DBA_ADVISOR_ACTIONS A WHERE A.TASK_ID = :B1 GROUP BY A.REC_ID) WHERE TOTAL_CNT = FILT_CNT)</pre_sqltext>
                </td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>
                    <a class="awr" name="49s332uhbnsma"></a>
                    49s332uhbnsma
                </td>
                <td class='awrnc'>
                    <pre_sqltext class="awr">declare
         vsn  varchar2(20);
            begin
              vsn := dbms_rcvman.getPackageVersion;
              :pkg_vsn:pkg_vsn_i := vsn;
              if vsn is not null then
                 :pkg_vsnub4 :=
                   to_number(substr(vsn, 1, 2) || substr(vsn, 4, 2) ||
                             substr(vsn, 7, 2) || nvl(substr(vsn, 10, 2), '00'));
              end if;
            end;</pre_sqltext>
                </td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>
                    <a class="awr" name="59bzmywfuhpdd"></a>
                    59bzmywfuhpdd
                </td>
                <td class='awrc'>
                    <pre_sqltext class="awr">insert into syn$(obj#, node, owner, name)values(:1, :2, :3, :4)</pre_sqltext>
                </td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>
                    <a class="awr" name="5n48v6nam7jg2"></a>
                    5n48v6nam7jg2
                </td>
                <td class='awrnc'>
                    <pre_sqltext class="awr">insert into  wrh$_instance_recovery  (dbid,  per_pdb,  con_dbid,  snap_id,  instance_number,  recovery_estimated_ios,  actual_redo_blks,  target_redo_blks,  log_file_size_redo_blks,  log_chkpt_timeout_redo_blks,  log_chkpt_interval_redo_blks,  fast_start_io_target_redo_blks,  target_mttr,  estimated_mttr,  ckpt_block_writes,  optimal_logfile_size,  estd_cluster_available_time,  writes_mttr,  writes_logfile_size,  writes_log_checkpoint_settings,  writes_other_settings,  writes_autotune,  writes_full_thread_ckpt) select  :dbid,  0 per_pdb,   :srcdbid  con_dbid,   :snap_id,  :instance_number,  recovery_estimated_ios,  actual_redo_blks,  target_redo_blks,  log_file_size_redo_blks,  log_chkpt_timeout_redo_blks,  log_chkpt_interval_redo_blks,  fast_start_io_target_redo_blks,  target_mttr,  estimated_mttr,  ckpt_block_writes,  optimal_logfile_size,  estd_cluster_available_time,  writes_mttr,  writes_logfile_size,  writes_log_checkpoint_settings,  writes_other_settings,  writes_autotune,  writes_full_thread_ckpt FROM   v$instance_recovery    instrecvry  WHERE (1 = 1) </pre_sqltext>
                </td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>
                    <a class="awr" name="5pj6mtazkhmdd"></a>
                    5pj6mtazkhmdd
                </td>
                <td class='awrc'>
                    <pre_sqltext class="awr">BEGIN /* KSXM:FLUSH DML_MON */    dbms_stats_internal.gather_scan_rate_by_mmon;  END;</pre_sqltext>
                </td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>
                    <a class="awr" name="5u7g54s63p4ts"></a>
                    5u7g54s63p4ts
                </td>
                <td class='awrnc'>
                    <pre_sqltext class="awr">select toid from type$ where package_obj#=:1 and typ_name=:2</pre_sqltext>
                </td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>
                    <a class="awr" name="5yv7yvjgjxugg"></a>
                    5yv7yvjgjxugg
                </td>
                <td class='awrc'>
                    <pre_sqltext class="awr">select TIME_WAITED_MICRO from V$SYSTEM_EVENT  where event = 'Shared IO Pool Memory'</pre_sqltext>
                </td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>
                    <a class="awr" name="6dnx0v6dtg4xj"></a>
                    6dnx0v6dtg4xj
                </td>
                <td class='awrnc'>
                    <pre_sqltext class="awr">select * from empTest</pre_sqltext>
                </td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>
                    <a class="awr" name="6wm3n4d7bnddg"></a>
                    6wm3n4d7bnddg
                </td>
                <td class='awrc'>
                    <pre_sqltext class="awr">SELECT source,         (case when time_secs &lt;1 then 1 else time_secs end) as time_secs,         operation  FROM   ( SELECT  1  as source,                  trunc((sysdate - cast(ll.log_date as date)) * 86400)                   as time_secs,                  decode(ll.operation,                         'OPEN',   0                        ,   1 ) as operation,                  ll.log_id as log_id          FROM  DBA_SCHEDULER_WINDOW_LOG ll ,                  ( SELECT max(l.log_id) as max_log_id                   FROM  DBA_SCHEDULER_WINDOW_LOG l ,                          DBA_SCHEDULER_WINGROUP_MEMBERS m                   WHERE  l.window_name = m.window_name                     AND  m.window_group_name = 'MAINTENANCE_WINDOW_GROUP'                     AND  l.operation in ('OPEN',  'CLOSE')                     AND  CAST(l.log_date AS DATE) &lt;( SELECT cast(min(end_interval_time) as date) as btime FROM  WRM$_SNAPSHOT bsi  WHERE  bsi.dbid = :dbid  AND bsi.instance_number = :inst  AND bsi.snap_id = :bid                                                     )               ) max_log          WHERE  ll.log_id = max_log.max_log_id          UNION ALL          SELECT  2  as source,                   trunc((sysdate - cast(l.log_date as date)) * 86400)                   as time_secs,                  decode(l.operation,                         'OPEN',   0                        ,   1 ) as operation,                  l.log_id as log_id          FROM  DBA_SCHEDULER_WINDOW_LOG l ,                 DBA_SCHEDULER_WINGROUP_MEMBERS m          WHERE  l.window_name = m.window_name            AND  m.window_group_name = 'MAINTENANCE_WINDOW_GROUP'            AND  l.operation in ('OPEN',  'CLOSE')            AND  CAST(l.log_date AS DATE) &lt;= ( SELECT cast(max(end_interval_time) as date) as etime FROM  WRM$_SNAPSHOT esi  WHERE  esi.dbid = :dbid  AND esi.instance_number = :inst  AND esi.snap_id = :eid                                             )           AND  CAST(l.log_date AS DATE) &gt;= ( SELECT cast(min(end_interval_time) as date) as btime FROM  WRM$_SNAPSHOT bsi  WHERE  bsi.dbid = :dbid  AND bsi.instance_number = :inst  AND bsi.snap_id = :bid                                             )         UNION ALL          SELECT  0  as source,                  trunc((sysdate - et.etime) * 86400) as time_secs,                   3  as operation,                  0 as log_id          FROM (  SELECT cast(max(end_interval_time) as date) as etime FROM  WRM$_SNAPSHOT esi  WHERE  esi.dbid = :dbid  AND esi.instance_number = :inst  AND esi.snap_id = :eid               ) et          UNION ALL          SELECT  0  as source,                  trunc((sysdate - bt.btime) * 86400) as time_secs,                   2  as operation,                  0 as log_id          FROM (  SELECT cast(min(end_interval_time) as date) as btime FROM  WRM$_SNAPSHOT bsi  WHERE  bsi.dbid = :dbid  AND bsi.instance_number = :inst  AND bsi.snap_id = :bid               ) bt        )  WHERE time_secs &gt;= 0  ORDER BY source ASC,  time_secs DESC,  log_id ASC </pre_sqltext>
                </td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>
                    <a class="awr" name="717y2t45jxz4d"></a>
                    717y2t45jxz4d
                </td>
                <td class='awrnc'>
                    <pre_sqltext class="awr">UPDATE WRI$_ADV_FINDINGS SET FILTERED = 'Y' WHERE TASK_ID = :B1 AND ID IN (SELECT FINDING_ID FROM (SELECT R.FINDING_ID AS FINDING_ID,  COUNT(*) AS TOTAL_CNT,  SUM(CASE WHEN R.FILTERED = 'Y' THEN 1 ELSE 0 END) AS FILT_CNT FROM WRI$_ADV_RECOMMENDATIONS R WHERE R.TASK_ID = :B1 GROUP BY R.FINDING_ID) WHERE TOTAL_CNT = FILT_CNT) AND ID IN (SELECT F.FINDING_ID FROM WRI$_ADV_ADDM_FDG F,  X$KEHF X WHERE F.TASK_ID = :B1 AND F.ADDM_FDG_ID = X.FINDING_ID AND BITAND(X.FLAG,  8) &lt;&gt;0)</pre_sqltext>
                </td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>
                    <a class="awr" name="772s25v1y0x8k"></a>
                    772s25v1y0x8k
                </td>
                <td class='awrc'>
                    <pre_sqltext class="awr">select shared_pool_size_for_estimate s,           shared_pool_size_factor * 100 f,           estd_lc_load_time l,  0             from v$shared_pool_advice</pre_sqltext>
                </td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>
                    <a class="awr" name="7am4w4pp3nwtm"></a>
                    7am4w4pp3nwtm
                </td>
                <td class='awrnc'>
                    <pre_sqltext class="awr">select count(*) from undo$</pre_sqltext>
                </td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>
                    <a class="awr" name="7cv2t2gpf2zkj"></a>
                    7cv2t2gpf2zkj
                </td>
                <td class='awrc'>
                    <pre_sqltext class="awr">insert into  wrh$_con_sys_time_model  (dbid,  per_pdb,  con_dbid,  snap_id,  instance_number,   stat_id,  value)  select  :dbid,  0 per_pdb,   :srcdbid  con_dbid,   :snap_id,  :instance_number,   stat_id,  value  FROM   v$con_sys_time_model    systm  WHERE (1 = 1) </pre_sqltext>
                </td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>
                    <a class="awr" name="8swypbbr0m372"></a>
                    8swypbbr0m372
                </td>
                <td class='awrnc'>
                    <pre_sqltext class="awr">select order#, columns, types from access$ where d_obj#=:1</pre_sqltext>
                </td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>
                    <a class="awr" name="9gumgzs3rf5cw"></a>
                    9gumgzs3rf5cw
                </td>
                <td class='awrc'>
                    <pre_sqltext class="awr">insert into  WRH$_EVENT_HISTOGRAM  (dbid,  per_pdb,  con_dbid,  snap_id,  instance_number,      event_id,  wait_time_milli,  wait_count ) select  :dbid,  0 per_pdb,   :srcdbid  con_dbid,   :snap_id,  :instance_number,         d.ksledhash,  s.kslsesmaxdur/1024,         s.kslsesval  FROM   x$kslseshist_micro   s,   x$ksled   d  WHERE (1 = 1)   and s.kslsesenum = d.indx   and s.kslsesval &gt;0 </pre_sqltext>
                </td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>
                    <a class="awr" name="9qrhhm7pf2ghv"></a>
                    9qrhhm7pf2ghv
                </td>
                <td class='awrnc'>
                    <pre_sqltext class="awr">insert into  wrh$_mvparameter  (dbid,  per_pdb,  con_dbid,  snap_id,  instance_number,  parameter_hash,  ordinal,  value,  isdefault,  ismodified)  select  :dbid,  0 per_pdb,   :srcdbid  con_dbid,   :snap_id,  :instance_number,  sv.hash,  sv.ordinal,  substr(sv.value,  1,  512),  sv.isdefault,  sv.ismodified  from  v$system_parameter2    sv  where exists (select 1 from  v$system_parameter4    i  where i.num = sv.num                    and bitand(i.param_flag, 32) = 32) </pre_sqltext>
                </td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>
                    <a class="awr" name="9sg6u8xys290z"></a>
                    9sg6u8xys290z
                </td>
                <td class='awrc'>
                    <pre_sqltext class="awr">select count(*) num_enabled,  sum(case optimizer_stats when 'ENABLED' then 1 else 0 end) stats_enabled from dba_autotask_window_clients where autotask_status = 'ENABLED'</pre_sqltext>
                </td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>
                    <a class="awr" name="9wncfacx0nj9h"></a>
                    9wncfacx0nj9h
                </td>
                <td class='awrnc'>
                    <pre_sqltext class="awr">insert into smon_scn_time (thread,  time_mp,  time_dp,  scn,  scn_wrp,  scn_bas,  num_mappings,  tim_scn_map) values (0,  :1,  :2,  :3,  :4,  :5,  :6,  :7)</pre_sqltext>
                </td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>
                    <a class="awr" name="9x2prazfz86dz"></a>
                    9x2prazfz86dz
                </td>
                <td class='awrc'>
                    <pre_sqltext class="awr">select s.file#,  s.block#,  s.ts#,  t.obj#,  s.hwmincr,  t.obj# from tab$ t,  seg$ s where bitand(s.spare1,  4503599627370496) = 4503599627370496 and bitand(s.spare1,  65536) &lt;&gt;65536  and s.file# = t.file# and s.ts# = t.ts# and s.block# = t.block# UNION  select s.file#,  s.block#,  s.ts#,  t.obj#,  s.hwmincr,  tab.obj# from tabpart$ t,  tab$ tab,  seg$ s  where bitand(s.spare1,  4503599627370496) = 4503599627370496 and bitand(s.spare1,  65536) &lt;&gt;65536  and s.file# = t.file# and s.ts# = t.ts# and s.block# = t.block# and tab.obj# = t.bo# UNION  select s.file#,  s.block#,  s.ts#,  t.obj#,  s.hwmincr,   tab.obj# from tabsubpart$ t,  tab$ tab,  tabcompart$ tcp,   seg$ s  where bitand(s.spare1,  4503599627370496) = 4503599627370496 and bitand(s.spare1,  65536) &lt;&gt;65536  and s.file# = t.file# and s.ts# = t.ts# and s.block# = t.block# and t.pobj# = tcp.obj# and tab.obj# = tcp.bo#</pre_sqltext>
                </td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>
                    <a class="awr" name="a95n8p4vpxmps"></a>
                    a95n8p4vpxmps
                </td>
                <td class='awrnc'>
                    <pre_sqltext class="awr">begin prvt_hdm.execute_slave_actions; end;</pre_sqltext>
                </td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>
                    <a class="awr" name="aca4xvmz0rzup"></a>
                    aca4xvmz0rzup
                </td>
                <td class='awrc'>
                    <pre_sqltext class="awr">SELECT DISTINCT e.instance_number  FROM    WRM$_SNAP_ERROR e ,   X$KEHSQT x  WHERE e.table_name = x.name   AND  x.ver_type = :edge  AND  x.critical = 'Y'   AND  e.dbid = :dbid  AND e.instance_number = :inst  AND e.snap_id IN (:bid,  :eid) </pre_sqltext>
                </td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>
                    <a class="awr" name="acmvv4fhdc9zh"></a>
                    acmvv4fhdc9zh
                </td>
                <td class='awrnc'>
                    <pre_sqltext class="awr">select obj#, type#, ctime, mtime, stime,  status,  dataobj#,  flags,  oid$,  spare1,  spare2,  spare3,  signature,  spare7,  spare8,  spare9,  nvl(dflcollid,  16382),  creappid,  creverid,  modappid,  modverid,  crepatchid,  modpatchid from obj$ where owner#=:1 and name=:2 and namespace=:3 and remoteowner is null and linkname is null and subname is null</pre_sqltext>
                </td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>
                    <a class="awr" name="aykvshm7zsabd"></a>
                    aykvshm7zsabd
                </td>
                <td class='awrc'>
                    <pre_sqltext class="awr">select size_for_estimate,                       size_factor * 100 f,                     estd_physical_read_time,                 estd_physical_reads              from v$db_cache_advice where id = '3'</pre_sqltext>
                </td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>
                    <a class="awr" name="b13g21mgg8y98"></a>
                    b13g21mgg8y98
                </td>
                <td class='awrnc'>
                    <pre_sqltext class="awr">insert /* KSXM:TAKE_SNPSHOT */ into sys.optstat_snapshot$ (obj#,  inserts,  updates,  deletes,  timestamp,  flags) (select m.obj#,  m.inserts,  m.updates,  m.deletes,  systimestamp,   dbms_stats_advisor.compute_volatile_flag(    m.obj#,  m.flags,  :flags,  m.inserts,  m.updates,  m.deletes,     s.inserts,  s.updates,  s.deletes,  null,     nvl(to_number(p.valchar),  :global_stale_pcnt),  s.gather) flags from sys.mon_mods_all$ m,  (select si.obj#,  max(si.inserts) inserts,  max(si.updates) updates,     max(si.deletes) deletes,  decode(bitand(max(si.flags),  :gather_flag),  0,                                'NO_GATHER',  'GATHER') gather,     max(si.timestamp) timestamp  from sys.optstat_snapshot$ si,   (select obj#,  max(timestamp) ts from sys.optstat_snapshot$   group by obj#) sm  where si.obj# = sm.obj# and si.timestamp = sm.ts  group by si.obj#) s,  sys.optstat_user_prefs$ p where m.obj# = s.obj#(+)  and m.obj# = p.obj#(+) and pname(+) = 'STALE_PERCENT'  and dbms_stats_advisor.check_mmon_policy_violation(rownum,  6,  2) = 0) </pre_sqltext>
                </td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>
                    <a class="awr" name="bjck50zs3nc95"></a>
                    bjck50zs3nc95
                </td>
                <td class='awrc'>
                    <pre_sqltext class="awr">insert into  WRH$_SYSSTAT  (dbid,  per_pdb,  con_dbid,  snap_id,  instance_number,  stat_id,  value)  select /*+ use_hash(v$sysstat) */  :dbid,  0 per_pdb,   :srcdbid  con_dbid,   :snap_id,  :instance_number,  stat_id,  value FROM   v$sysstat    sysstat  WHERE (1 = 1) </pre_sqltext>
                </td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>
                    <a class="awr" name="bvv2ffv48yq76"></a>
                    bvv2ffv48yq76
                </td>
                <td class='awrnc'>
                    <pre_sqltext class="awr">DECLARE job BINARY_INTEGER := :job;  next_date TIMESTAMP WITH TIME ZONE := :mydate;  broken BOOLEAN := FALSE;  job_name VARCHAR2(128) := :job_name;  job_subname VARCHAR2(128) := :job_subname;  job_owner VARCHAR2(128) := :job_owner;  job_start TIMESTAMP WITH TIME ZONE := :job_start;  job_scheduled_start TIMESTAMP WITH TIME ZONE := :job_scheduled_start;  window_start TIMESTAMP WITH TIME ZONE := :window_start;  window_end TIMESTAMP WITH TIME ZONE := :window_end;  chain_id VARCHAR2(14) :=  :chainid;  credential_owner VARCHAR2(128) := :credown;  credential_name  VARCHAR2(128) := :crednam;  destination_owner VARCHAR2(128) := :destown;  destination_name VARCHAR2(128) := :destnam;  job_dest_id varchar2(14) := :jdestid;  log_id number := :log_id;  BEGIN  sys.dbms_streams_auto_int.clean_recoverable_script;  :mydate := next_date; IF broken THEN :b := 1; ELSE :b := 0; END IF; END; </pre_sqltext>
                </td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>
                    <a class="awr" name="c3utnxsnrx8tk"></a>
                    c3utnxsnrx8tk
                </td>
                <td class='awrc'>
                    <pre_sqltext class="awr">update obj$ set obj#=:4,  type#=:5, ctime=:6, mtime=:7, stime=:8, status=:9, dataobj#=:10, flags=:11, oid$=:12, spare1=:13, spare2=:14, spare3=:15, signature=:16, spare7=:17, spare8=:18, spare9=:19,  dflcollid=decode(:20, 0, null, :20), creappid=:21, creverid=:22,  modappid=:23, modverid=:24, crepatchid=:25, modpatchid=:26 where owner#=:1 and name=:2 and namespace=:3 and remoteowner is null and linkname is null and subname is null</pre_sqltext>
                </td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>
                    <a class="awr" name="c5pf32b3arczh"></a>
                    c5pf32b3arczh
                </td>
                <td class='awrnc'>
                    <pre_sqltext class="awr">select '&quot;'||name||'&quot;'||decode(type#, 1, decode(charsetform, 2, 'NVARCHAR2('||decode(bitand(property, 8388608), 8388608, decode(spare3, 0, 1, spare3)||')', 'BYTECOUNT=&gt;'||decode(length, 0, 1, length)||')'), 'VARCHAR2('||decode(bitand(property, 8388608), 8388608, decode(spare3, 0, 1, spare3)||' char)', decode(length, 0, 1, length)||' byte)')), 2, decode(scale, null, decode(precision#, null, 'NUMBER', 'FLOAT('||precision#||')'), 'NUMBER('||decode(precision#, null, '38',  precision#)||', '||scale||')'), 8, 'LONG', 9, 'VARCHAR('||(decode(length, 0, 1, length))||')', 12, 'DATE', 23, 'RAW('||length||')', 24, 'LONG RAW', 69, 'ROWID', 96, decode(charsetform, 2, 'NCHAR('||decode(bitand(property, 8388608), 8388608, decode(spare3, 0, 1, spare3)||')', 'BYTECOUNT=&gt;'||decode(length, 0, 1, length)||')'), 'CHAR('||decode(bitand(property, 8388608), 8388608, decode(spare3, 0, 1, spare3)||' char)', decode(length, 0, 1, length)||' byte)')), 97, 'VARCHAR('||(decode(length, 0, 1, length))|| ')', 105, 'MLSLABEL', 106, 'MLSLABEL', 112, decode(charsetform, 2, 'NCLOB', 'CLOB'), 113, 'BLOB', 114, 'BFILE', 115, decode(charsetform, 2, 'NCFILE', 'CFILE'), 178, 'TIME('||scale||')', 179, 'TIME('||scale||') WITH TIME ZONE', 180, 'TIMESTAMP('||scale||')', 181, 'TIMESTAMP('||scale||') WITH TIME ZONE', 231, 'TIMESTAMP('||scale||') WITH LOCAL TIME ZONE', 182, 'INTERVAL YEAR('||NVL(precision#,  0)||') TO MONTH', 183, 'INTERVAL DAY('||NVL(precision#,  0)||') TO SECOND('||scale||')', 208, 'UROWID('||spare1||')', 100, 'BINARY_FLOAT', 101, 'BINARY_DOUBLE', 'UNDEFINED')||decode(null$, 0, '', ' NOT NULL')||decode(bitand(property,  32),  0,  ', ',  ' HIDDEN, '), name,  type#,  intcol#,  null$,  bitand(property,  32),  nvl(collid,  0) from col$ where obj#=:1 and (bitand(property, 32) = 0 or   bitand(property,  4194304) &lt;&gt;0 or bitand(property,  17179869184) &lt;&gt;0) order by col#</pre_sqltext>
                </td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>
                    <a class="awr" name="c9059z5ksrf1x"></a>
                    c9059z5ksrf1x
                </td>
                <td class='awrc'>
                    <pre_sqltext class="awr">insert into  wrh$_latch  (dbid,  per_pdb,  con_dbid,  snap_id,  instance_number,  latch_hash,  level#,  gets,  misses,     sleeps,  immediate_gets,  immediate_misses,  spin_gets,  sleep1,     sleep2,  sleep3,  sleep4,  wait_time)  select  :dbid,  0 per_pdb,   :srcdbid  con_dbid,   :snap_id,  :instance_number,   hash,  level#,  gets,     misses,  sleeps,  immediate_gets,  immediate_misses,  spin_gets,     sleep1,  sleep2,  sleep3,  sleep4,  wait_time FROM   v$latch    ltch  WHERE (1 = 1) </pre_sqltext>
                </td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>
                    <a class="awr" name="c9umxngkc3byq"></a>
                    c9umxngkc3byq
                </td>
                <td class='awrnc'>
                    <pre_sqltext class="awr">select sql_id,  sql_exec_id,  dbop_name,  dbop_exec_id,  to_char(sql_exec_start,  'mm:dd:yyyy hh24:mi:ss'),  to_char(first_refresh_time,  'mm:dd:yyyy hh24:mi:ss'),  to_char(last_refresh_time,  'mm:dd:yyyy hh24:mi:ss'),  elapsed_time,  px_servers_allocated,  sid,  session_serial#,  key,  con_id from v$sql_monitor where report_id = 0 and       status != 'EXECUTING' and       status != 'QUEUED' and       px_qcsid is null and       last_refresh_time &gt;(select nvl(last_cycle_time,  sysdate-(5/1440))          from v$sys_report_stats)</pre_sqltext>
                </td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>
                    <a class="awr" name="cgtc5gb7c4g07"></a>
                    cgtc5gb7c4g07
                </td>
                <td class='awrc'>
                    <pre_sqltext class="awr">select dbid,  status_flag from wrm$_wr_control order by mrct_snap_time_num desc</pre_sqltext>
                </td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>
                    <a class="awr" name="ct6c4h224pxgz"></a>
                    ct6c4h224pxgz
                </td>
                <td class='awrnc'>
                    <pre_sqltext class="awr">BEGIN
  BEGIN
    IF (sys.is_vpd_enabled(sys.dictionary_obj_owner,  sys.dictionary_obj_name,  xdb.DBMS_XDBZ.IS_ENABLED_CONTENTS)) THEN
      xdb.XDB_PITRIG_PKG.pitrig_truncate(sys.dictionary_obj_owner,  sys.dictionary_obj_name);
    ELSIF (sys.is_vpd_enabled(sys.dictionary_obj_owner,  sys.dictionary_obj_name,  xdb.DBMS_XDBZ.IS_ENABLED_RESMETADATA)) THEN
      xdb.XDB_PITRIG_PKG.pitrig_dropmetadata(sys.dictionary_obj_owner,  sys.dictionary_obj_name);
    END IF;
  EXCEPTION
    WHEN OTHERS THEN
     null;
  END;
END;</pre_sqltext>
                </td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>
                    <a class="awr" name="cvfzdcvq3ck9b"></a>
                    cvfzdcvq3ck9b
                </td>
                <td class='awrc'>
                    <pre_sqltext class="awr">delete from plscope_action$ where obj#=:1</pre_sqltext>
                </td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>
                    <a class="awr" name="d1m8g1r0jntpj"></a>
                    d1m8g1r0jntpj
                </td>
                <td class='awrnc'>
                    <pre_sqltext class="awr">begin
         :vsn_min := dbms_backup_restore.protocol_version_number_min;
         :rel_min := dbms_backup_restore.protocol_release_number_min;
         :upd_min := dbms_backup_restore.protocol_update_number_min;
         :cmp_min := 0;

         :vsn_max := dbms_backup_restore.protocol_version_number_max;
         :rel_max := dbms_backup_restore.protocol_release_number_max;
         :upd_max := dbms_backup_restore.protocol_update_number_max;
         :cmp_max := 0;
         :pkg_vsn := to_char(:vsn_max,  'fm00')||'.'||
                     to_char(:rel_max,  'fm00')||'.'||
                     to_char(:upd_max,  'fm00')||'.'||
                     to_char(:cmp_max,  'fm00');
      end;</pre_sqltext>
                </td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>
                    <a class="awr" name="dbvj6jc977hqh"></a>
                    dbvj6jc977hqh
                </td>
                <td class='awrc'>
                    <pre_sqltext class="awr">insert /* QOSD */ into exp_head$ (exp_id,  objn,  sub_id,  fixed_cost,  text,  col_list,  flags,  ctime) values (:1,  :2,  :3,  :4,  :5,  :6,  :7,  :8)</pre_sqltext>
                </td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>
                    <a class="awr" name="dg0yzvqbxwkps"></a>
                    dg0yzvqbxwkps
                </td>
                <td class='awrnc'>
                    <pre_sqltext class="awr">SELECT dbin.instance_number,         dbin.db_name,  dbin.instance_name,  dbin.host_name,  dbin.version,         CASE WHEN s1.startup_time = s2.startup_time             THEN 0 ELSE 1 END as bounce,         CAST(s1.end_interval_time AS DATE) as begin_time,         CAST(s2.end_interval_time AS DATE) as end_time,         ROUND((cast(                (case when s2.end_interval_time &gt;s1.end_interval_time                     then s2.end_interval_time else s1.end_interval_time                 end) as date) -               cast(s1.end_interval_time as date)) * 86400) as int_secs,         CASE WHEN (s1.status &lt;&gt;0 OR s2.status &lt;&gt;0)             THEN 1 ELSE 0 END as err_detect,         round(          greatest(           (extract(day from s2.flush_elapsed) * 86400) +            (extract(hour from s2.flush_elapsed) * 3600) +             (extract(minute from s2.flush_elapsed) * 60) +              extract(second from s2.flush_elapsed),            (extract(day from s1.flush_elapsed) * 86400) +            (extract(hour from s1.flush_elapsed) * 3600) +             (extract(minute from s1.flush_elapsed) * 60) +              extract(second from s1.flush_elapsed), 0        )) as max_flush_secs,         DECODE(dbin.cdb,  'YES',  1,  0) as is_cdb,         CASE WHEN (nvl(dbin.cdb, 'NO') = 'YES'          AND dbin.cdb_root_dbid IS NOT NULL AND wr.src_dbid IS NOT NULL               AND dbin.cdb_root_dbid &lt;&gt;wr.src_dbid)             THEN 1 ELSE 0 END as is_pdb,         DECODE(p.val,  'DWCS',  1,  0) as is_adwh,         DECODE(p.val,  'PAAS',  1,  'EECS',  1,  0) as is_aoltp,         CASE WHEN nvl(dbin.database_role,  'PRIMARY') &lt;&gt;'PRIMARY'             THEN 1 ELSE 0 END as is_read_only  FROM    WRM$_SNAPSHOT s1 ,   WRM$_DATABASE_INSTANCE dbin ,   WRM$_SNAPSHOT s2 ,   WRM$_WR_CONTROL wr ,         (SELECT MAX(UPPER(pr.value)) as val FROM  WRH$_PARAMETER pr         WHERE pr.dbid = :dbid          AND pr.snap_id &gt;= :bid          AND pr.snap_id &lt;= :eid          AND pr.parameter_hash =          (SELECT MAX(pn.parameter_hash) FROM  WRH$_PARAMETER_NAME pn           WHERE  pn.parameter_name = '_cloud_service_type'             AND  pn.dbid = :dbid)) p  WHERE  s1.dbid = :dbid  AND   s2.dbid = :dbid  AND   s1.instance_number = s2.instance_number   AND   dbin.instance_number = s1.instance_number   AND   s1.snap_id  = :bid  AND   s2.snap_id = :eid  AND   dbin.dbid = s1.dbid   AND   dbin.startup_time = s1.startup_time   AND   wr.dbid = s1.dbid  and dbin.instance_number = :inst</pre_sqltext>
                </td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>
                    <a class="awr" name="djpp498nvsryc"></a>
                    djpp498nvsryc
                </td>
                <td class='awrc'>
                    <pre_sqltext class="awr">insert into  wrh$_parameter  (dbid,  per_pdb,  con_dbid,  snap_id,  instance_number,  parameter_hash,  value,  isdefault,  ismodified)  select  :dbid,  0 per_pdb,   :srcdbid  con_dbid,   :snap_id,  :instance_number,  hash,  substr(value,  1,  512),  isdefault,  ismodified  from  v$system_parameter    sp </pre_sqltext>
                </td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>
                    <a class="awr" name="drktaf71uygnb"></a>
                    drktaf71uygnb
                </td>
                <td class='awrnc'>
                    <pre_sqltext class="awr">BEGIN
          sys.prvt_hdm.auto_execute(
            db_id =&gt;:bind_dbid,
            inst_id =&gt;:bind_inst,
            end_snap =&gt;:bind_snap,
            time_left_in_secs =&gt;:bind_time);
        END;</pre_sqltext>
                </td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>
                    <a class="awr" name="f3ww8rgva3hrs"></a>
                    f3ww8rgva3hrs
                </td>
                <td class='awrc'>
                    <pre_sqltext class="awr">update /* KSXM:FLUSH COL */ sys.col_usage$ set                  equality_preds    = equality_preds    + decode(bitand(:flag, 1), 0, 0, 1),    equijoin_preds    = equijoin_preds    + decode(bitand(:flag, 2), 0, 0, 1),    nonequijoin_preds = nonequijoin_preds + decode(bitand(:flag, 4), 0, 0, 1),    range_preds       = range_preds       + decode(bitand(:flag, 8), 0, 0, 1),    like_preds        = like_preds        + decode(bitand(:flag, 16), 0, 0, 1),    null_preds        = null_preds        + decode(bitand(:flag, 32), 0, 0, 1),    flags             = flags + :flag - bitand(flags, :flag),     timestamp = :time where obj# = :objn and intcol# = :coln</pre_sqltext>
                </td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>
                    <a class="awr" name="f5yv529g61agb"></a>
                    f5yv529g61agb
                </td>
                <td class='awrnc'>
                    <pre_sqltext class="awr">update wrm$_wr_control    set snap_interval = :bind1,  snapint_num = :bind2,  retention = :bind3,       retention_num = :bind4,  most_recent_snap_id = :bind5,       most_recent_snap_time = :bind6,  mrct_snap_time_num = :bind7,       status_flag = :bind8,  most_recent_purge_time = :bind9,       mrct_purge_time_num = :bind10,       most_recent_split_id = :bind11,  most_recent_split_time = :bind12,       swrf_version = :bind13,  registration_status = :bind14,       mrct_baseline_id = :bind15,  topnsql = :bind16,        mrct_bltmpl_id = :bind17,  src_dbid = :bind18,        src_dbname = :bind19,  t2s_dblink = :bind20,        flush_type = :bind21,  snap_align = :bind22,        mrct_snap_step_tm = :bind23,        mrct_snap_step_id = :bind24,        tablespace_name = :bind25  where dbid = :dbid</pre_sqltext>
                </td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>
                    <a class="awr" name="f705bwx3q0ydq"></a>
                    f705bwx3q0ydq
                </td>
                <td class='awrc'>
                    <pre_sqltext class="awr">select count(*) from dba_autotask_window_clients c,  (select window_name,  max(log_date) max_log_date from dba_scheduler_window_log where operation = 'OPEN' group by window_name) wo,  (select window_name,  max(log_date) max_log_date from dba_scheduler_window_log where operation = 'CLOSE' group by window_name) wc where c.window_name = wo.window_name and c.optimizer_stats = 'ENABLED' and wo.window_name = wc.window_name and wo.max_log_date &lt;wc.max_log_date and wc.window_name not in (select h.window_name from dba_autotask_job_history h where h.client_name = 'auto optimizer stats collection' and h.job_start_time between wo.max_log_date and wc.max_log_date) </pre_sqltext>
                </td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>
                    <a class="awr" name="f7xnvp44nukp7"></a>
                    f7xnvp44nukp7
                </td>
                <td class='awrnc'>
                    <pre_sqltext class="awr">insert into  wrm$_snapshot_details  (snap_id, dbid, instance_number, table_id, begin_time, end_time, step_id)    values (:snap_id, :dbid, :instance_number, :bind1, :bind2, :bind3, :step_id)</pre_sqltext>
                </td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>
                    <a class="awr" name="g0t052az3rx44"></a>
                    g0t052az3rx44
                </td>
                <td class='awrc'>
                    <pre_sqltext class="awr">select name, intcol#, segcol#, type#, length, nvl(precision#, 0), decode(type#, 2, nvl(scale, -127/*MAXSB1MINAL*/), 178, scale, 179, scale, 180, scale, 181, scale, 182, scale, 183, scale, 231, scale, 0), null$, fixedstorage, nvl(deflength, 0), default$, rowid, col#, property,  nvl(charsetid, 0), nvl(charsetform, 0), spare1, spare2, nvl(spare3, 0),  nvl(evaledition#, 1), nvl(unusablebefore#, 0), nvl(unusablebeginning#, 0),  case when (type# in (1, 8, 9, 96, 112)) then nvl(collid,  16382) else 0 end case,  nvl(collintcol#, 0),  nvl(acdrrescol#,  0),  nvl(spare7,  0),  nvl(spare9,  0),  nvl(spare10,  0) from col$ where obj#=:1 order by intcol#</pre_sqltext>
                </td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>
                    <a class="awr" name="gjaap3w3qbf8c"></a>
                    gjaap3w3qbf8c
                </td>
                <td class='awrnc'>
                    <pre_sqltext class="awr">select count(*) from ilmobj$ where rownum = 1</pre_sqltext>
                </td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>
                    <a class="awr" name="grwydz59pu6mc"></a>
                    grwydz59pu6mc
                </td>
                <td class='awrc'>
                    <pre_sqltext class="awr">select text from view$ where rowid=:1</pre_sqltext>
                </td>
            </tr>
        </table>
        <p/>
        <a class="awr" href="#22">Back to SQL Statistics</a>
        <br/>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <p/>
        <a class="awr" name="23"></a>
        <h2 class="awr">Instance Activity Statistics
</h2>
        <ul>
            <li class="awr">
                <a class="awr" href="#1200">Key Instance Activity Stats</a>
            </li>
            <li class="awr">
                <a class="awr" href="#1250">Instance Activity Stats</a>
            </li>
            <li class="awr">
                <a class="awr" href="#1300">Instance Activity Stats - Absolute Values</a>
            </li>
            <li class="awr">
                <a class="awr" href="#1400">Instance Activity Stats - Thread Activity</a>
            </li>
        </ul>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <a class="awr" name="1200"></a>
        <h3 class="awr">Key Instance Activity Stats</h3>
        <ul>
            <li class="awr">Ordered by statistic name</li>
        </ul>
        <table border="0" class="tdiff" summary="This table displays Key Instance activity statistics. For each instance, activity total, activity per second, and activity per transaction are displayed">
            <tr>
                <th class="awrbg" scope="col">Statistic</th>
                <th class="awrbg" scope="col">Total</th>
                <th class="awrbg" scope="col">per Second</th>
                <th class="awrbg" scope="col">per Trans</th>
            </tr>
            <tr>
                <td scope="row" class='awrc'>db block changes</td>
                <td align="right" class='awrc'>14,603</td>
                <td align="right" class='awrc'>4.08</td>
                <td align="right" class='awrc'>584.12</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>execute count</td>
                <td align="right" class='awrnc'>3,522</td>
                <td align="right" class='awrnc'>0.98</td>
                <td align="right" class='awrnc'>140.88</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>logons cumulative</td>
                <td align="right" class='awrc'>37</td>
                <td align="right" class='awrc'>0.01</td>
                <td align="right" class='awrc'>1.48</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>opened cursors cumulative</td>
                <td align="right" class='awrnc'>2,822</td>
                <td align="right" class='awrnc'>0.79</td>
                <td align="right" class='awrnc'>112.88</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>parse count (total)</td>
                <td align="right" class='awrc'>2,215</td>
                <td align="right" class='awrc'>0.62</td>
                <td align="right" class='awrc'>88.60</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>parse time elapsed</td>
                <td align="right" class='awrnc'>23</td>
                <td align="right" class='awrnc'>0.01</td>
                <td align="right" class='awrnc'>0.92</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>physical reads</td>
                <td align="right" class='awrc'>779</td>
                <td align="right" class='awrc'>0.22</td>
                <td align="right" class='awrc'>31.16</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>physical writes</td>
                <td align="right" class='awrnc'>1,301</td>
                <td align="right" class='awrnc'>0.36</td>
                <td align="right" class='awrnc'>52.04</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>redo size</td>
                <td align="right" class='awrc'>4,468,872</td>
                <td align="right" class='awrc'>1,247.94</td>
                <td align="right" class='awrc'>178,754.88</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>session cursor cache hits</td>
                <td align="right" class='awrnc'>1,998</td>
                <td align="right" class='awrnc'>0.56</td>
                <td align="right" class='awrnc'>79.92</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>session logical reads</td>
                <td align="right" class='awrc'>36,000</td>
                <td align="right" class='awrc'>10.05</td>
                <td align="right" class='awrc'>1,440.00</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>user calls</td>
                <td align="right" class='awrnc'>138</td>
                <td align="right" class='awrnc'>0.04</td>
                <td align="right" class='awrnc'>5.52</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>user commits</td>
                <td align="right" class='awrc'>25</td>
                <td align="right" class='awrc'>0.01</td>
                <td align="right" class='awrc'>1.00</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>workarea executions - optimal</td>
                <td align="right" class='awrnc'>609</td>
                <td align="right" class='awrnc'>0.17</td>
                <td align="right" class='awrnc'>24.36</td>
            </tr>
        </table>
        <p/>
        <hr align="left" width="20%"/>
        <p/>
        <a class="awr" href="#23">Back to Instance Activity Statistics</a>
        <br/>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <a class="awr" name="1250"></a>
        <h3 class="awr">Instance Activity Stats</h3>
        <ul>
            <li class="awr">Ordered by statistic name</li>
        </ul>
        <table border="0" class="tdiff" summary="This table displays Instance activity statistics. For each instance, activity total, activity per second, and activity per transaction are displayed">
            <tr>
                <th class="awrbg" scope="col">Statistic</th>
                <th class="awrbg" scope="col">Total</th>
                <th class="awrbg" scope="col">per Second</th>
                <th class="awrbg" scope="col">per Trans</th>
            </tr>
            <tr>
                <td scope="row" class='awrc'>ASSM bg: segment fix monitor</td>
                <td align="right" class='awrc'>6</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>0.24</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>ASSM cbk:blocks examined</td>
                <td align="right" class='awrnc'>428</td>
                <td align="right" class='awrnc'>0.12</td>
                <td align="right" class='awrnc'>17.12</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>ASSM cbk:blocks marked full</td>
                <td align="right" class='awrc'>103</td>
                <td align="right" class='awrc'>0.03</td>
                <td align="right" class='awrc'>4.12</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>ASSM gsp:L1 bitmaps examined</td>
                <td align="right" class='awrnc'>360</td>
                <td align="right" class='awrnc'>0.10</td>
                <td align="right" class='awrnc'>14.40</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>ASSM gsp:L2 bitmap full</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>0.00</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>ASSM gsp:L2 bitmaps examined</td>
                <td align="right" class='awrnc'>281</td>
                <td align="right" class='awrnc'>0.08</td>
                <td align="right" class='awrnc'>11.24</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>ASSM gsp:Search all</td>
                <td align="right" class='awrc'>9</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>0.36</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>ASSM gsp:Search hint</td>
                <td align="right" class='awrnc'>7</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>0.28</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>ASSM gsp:Search steal</td>
                <td align="right" class='awrc'>9</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>0.36</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>ASSM gsp:bump HWM</td>
                <td align="right" class='awrnc'>9</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>0.36</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>ASSM gsp:get free block</td>
                <td align="right" class='awrc'>328</td>
                <td align="right" class='awrc'>0.09</td>
                <td align="right" class='awrc'>13.12</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>ASSM gsp:get free data block</td>
                <td align="right" class='awrnc'>267</td>
                <td align="right" class='awrnc'>0.07</td>
                <td align="right" class='awrnc'>10.68</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>ASSM gsp:get free index block</td>
                <td align="right" class='awrc'>60</td>
                <td align="right" class='awrc'>0.02</td>
                <td align="right" class='awrc'>2.40</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>ASSM gsp:good hint</td>
                <td align="right" class='awrnc'>222</td>
                <td align="right" class='awrnc'>0.06</td>
                <td align="right" class='awrnc'>8.88</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>ASSM rsv:fill reserve</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>0.04</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>ASSM wasted db state change</td>
                <td align="right" class='awrnc'>2</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>0.08</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>Batched IO (bound) vector count</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>0.00</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>Batched IO block miss count</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>0.00</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>Batched IO buffer defrag count</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>0.00</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>Batched IO double miss count</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>0.00</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>Batched IO same unit count</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>0.00</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>Batched IO single block count</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>0.00</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>Batched IO vector block count</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>0.00</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>Batched IO vector read count</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>0.00</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>Block Cleanout Optim referenced</td>
                <td align="right" class='awrc'>17</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>0.68</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>CCursor + sql area evicted</td>
                <td align="right" class='awrnc'>123</td>
                <td align="right" class='awrnc'>0.03</td>
                <td align="right" class='awrnc'>4.92</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>CPU used by this session</td>
                <td align="right" class='awrc'>913</td>
                <td align="right" class='awrc'>0.25</td>
                <td align="right" class='awrc'>36.52</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>CPU used when call started</td>
                <td align="right" class='awrnc'>11</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>0.44</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>CR blocks created</td>
                <td align="right" class='awrc'>43</td>
                <td align="right" class='awrc'>0.01</td>
                <td align="right" class='awrc'>1.72</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>Cached Commit SCN referenced</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>0.00</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>DBWR checkpoint buffers written</td>
                <td align="right" class='awrc'>1,268</td>
                <td align="right" class='awrc'>0.35</td>
                <td align="right" class='awrc'>50.72</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>DBWR checkpoints</td>
                <td align="right" class='awrnc'>14</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>0.56</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>DBWR transaction table writes</td>
                <td align="right" class='awrc'>66</td>
                <td align="right" class='awrc'>0.02</td>
                <td align="right" class='awrc'>2.64</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>DBWR undo block writes</td>
                <td align="right" class='awrnc'>342</td>
                <td align="right" class='awrnc'>0.10</td>
                <td align="right" class='awrnc'>13.68</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>DML statements retried</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>0.04</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>Effective IO time</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>0.00</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>HSC Heap Segment Block Changes</td>
                <td align="right" class='awrc'>1,507</td>
                <td align="right" class='awrc'>0.42</td>
                <td align="right" class='awrc'>60.28</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>Heap Segment Array Deletes</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>0.00</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>Heap Segment Array Inserts</td>
                <td align="right" class='awrc'>157</td>
                <td align="right" class='awrc'>0.04</td>
                <td align="right" class='awrc'>6.28</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>Heap Segment Array Updates</td>
                <td align="right" class='awrnc'>5</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>0.20</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>Heatmap BlkLevel Flushed</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>0.04</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>Heatmap BlkLevel Flushed to BF</td>
                <td align="right" class='awrnc'>1</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>0.04</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>Heatmap BlkLevel Ranges Flushed</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>0.04</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>Heatmap Blklevel Flush Task Count</td>
                <td align="right" class='awrnc'>1</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>0.04</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>KTFB alloc req</td>
                <td align="right" class='awrc'>13</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>0.52</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>KTFB alloc space (block)</td>
                <td align="right" class='awrnc'>2,818,048</td>
                <td align="right" class='awrnc'>786.95</td>
                <td align="right" class='awrnc'>112,721.92</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>KTFB alloc time (ms)</td>
                <td align="right" class='awrc'>559</td>
                <td align="right" class='awrc'>0.16</td>
                <td align="right" class='awrc'>22.36</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>KTFB apply req</td>
                <td align="right" class='awrnc'>16</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>0.64</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>KTFB apply time (ms)</td>
                <td align="right" class='awrc'>5,100</td>
                <td align="right" class='awrc'>1.42</td>
                <td align="right" class='awrc'>204.00</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>KTFB commit req</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>0.00</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>KTFB commit time (ms)</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>0.00</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>KTFB free req</td>
                <td align="right" class='awrnc'>14</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>0.56</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>KTFB free space (block)</td>
                <td align="right" class='awrc'>1,792</td>
                <td align="right" class='awrc'>0.50</td>
                <td align="right" class='awrc'>71.68</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>KTFB free time (ms)</td>
                <td align="right" class='awrnc'>11</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>0.44</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>LOB table id lookup cache misses</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>0.00</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>Requests to/from client</td>
                <td align="right" class='awrnc'>32</td>
                <td align="right" class='awrnc'>0.01</td>
                <td align="right" class='awrnc'>1.28</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>SMON posted for undo segment shrink</td>
                <td align="right" class='awrc'>3</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>0.12</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>SQL*Net roundtrips to/from client</td>
                <td align="right" class='awrnc'>33</td>
                <td align="right" class='awrnc'>0.01</td>
                <td align="right" class='awrnc'>1.32</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>active txn count during cleanout</td>
                <td align="right" class='awrc'>155</td>
                <td align="right" class='awrc'>0.04</td>
                <td align="right" class='awrc'>6.20</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>background timeouts</td>
                <td align="right" class='awrnc'>28,253</td>
                <td align="right" class='awrnc'>7.89</td>
                <td align="right" class='awrnc'>1,130.12</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>blocks cleaned out using minact</td>
                <td align="right" class='awrc'>391</td>
                <td align="right" class='awrc'>0.11</td>
                <td align="right" class='awrc'>15.64</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>buffer is not pinned count</td>
                <td align="right" class='awrnc'>7,371</td>
                <td align="right" class='awrnc'>2.06</td>
                <td align="right" class='awrnc'>294.84</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>buffer is pinned count</td>
                <td align="right" class='awrc'>6,734</td>
                <td align="right" class='awrc'>1.88</td>
                <td align="right" class='awrc'>269.36</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>bytes received via SQL*Net from client</td>
                <td align="right" class='awrnc'>10,707</td>
                <td align="right" class='awrnc'>2.99</td>
                <td align="right" class='awrnc'>428.28</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>bytes sent via SQL*Net to client</td>
                <td align="right" class='awrc'>9,551</td>
                <td align="right" class='awrc'>2.67</td>
                <td align="right" class='awrc'>382.04</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>calls to get snapshot scn: kcmgss</td>
                <td align="right" class='awrnc'>5,213</td>
                <td align="right" class='awrnc'>1.46</td>
                <td align="right" class='awrnc'>208.52</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>calls to kcmgas</td>
                <td align="right" class='awrc'>1,850</td>
                <td align="right" class='awrc'>0.52</td>
                <td align="right" class='awrc'>74.00</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>calls to kcmgcs</td>
                <td align="right" class='awrnc'>5,250</td>
                <td align="right" class='awrnc'>1.47</td>
                <td align="right" class='awrnc'>210.00</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>cell physical IO interconnect bytes</td>
                <td align="right" class='awrc'>192,527,872</td>
                <td align="right" class='awrc'>53,763.84</td>
                <td align="right" class='awrc'>7,701,114.88</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>change write time</td>
                <td align="right" class='awrnc'>5</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>0.20</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>cleanout - number of ktugct calls</td>
                <td align="right" class='awrc'>163</td>
                <td align="right" class='awrc'>0.05</td>
                <td align="right" class='awrc'>6.52</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>cleanouts and rollbacks - consistent read gets</td>
                <td align="right" class='awrnc'>2</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>0.08</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>cleanouts only - consistent read gets</td>
                <td align="right" class='awrc'>7</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>0.28</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>cluster key scan block gets</td>
                <td align="right" class='awrnc'>494</td>
                <td align="right" class='awrnc'>0.14</td>
                <td align="right" class='awrnc'>19.76</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>cluster key scans</td>
                <td align="right" class='awrc'>434</td>
                <td align="right" class='awrc'>0.12</td>
                <td align="right" class='awrc'>17.36</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>commit batch/immediate performed</td>
                <td align="right" class='awrnc'>29</td>
                <td align="right" class='awrnc'>0.01</td>
                <td align="right" class='awrnc'>1.16</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>commit batch/immediate requested</td>
                <td align="right" class='awrc'>29</td>
                <td align="right" class='awrc'>0.01</td>
                <td align="right" class='awrc'>1.16</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>commit cleanout failures: callback failure</td>
                <td align="right" class='awrnc'>15</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>0.60</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>commit cleanouts</td>
                <td align="right" class='awrc'>1,046</td>
                <td align="right" class='awrc'>0.29</td>
                <td align="right" class='awrc'>41.84</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>commit cleanouts successfully completed</td>
                <td align="right" class='awrnc'>1,031</td>
                <td align="right" class='awrnc'>0.29</td>
                <td align="right" class='awrnc'>41.24</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>commit immediate performed</td>
                <td align="right" class='awrc'>29</td>
                <td align="right" class='awrc'>0.01</td>
                <td align="right" class='awrc'>1.16</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>commit immediate requested</td>
                <td align="right" class='awrnc'>29</td>
                <td align="right" class='awrnc'>0.01</td>
                <td align="right" class='awrnc'>1.16</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>commit txn count during cleanout</td>
                <td align="right" class='awrc'>63</td>
                <td align="right" class='awrc'>0.02</td>
                <td align="right" class='awrc'>2.52</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>consistent changes</td>
                <td align="right" class='awrnc'>548</td>
                <td align="right" class='awrnc'>0.15</td>
                <td align="right" class='awrnc'>21.92</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>consistent gets</td>
                <td align="right" class='awrc'>21,389</td>
                <td align="right" class='awrc'>5.97</td>
                <td align="right" class='awrc'>855.56</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>consistent gets examination</td>
                <td align="right" class='awrnc'>3,175</td>
                <td align="right" class='awrnc'>0.89</td>
                <td align="right" class='awrnc'>127.00</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>consistent gets examination (fastpath)</td>
                <td align="right" class='awrc'>3,101</td>
                <td align="right" class='awrc'>0.87</td>
                <td align="right" class='awrc'>124.04</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>consistent gets from cache</td>
                <td align="right" class='awrnc'>21,389</td>
                <td align="right" class='awrnc'>5.97</td>
                <td align="right" class='awrnc'>855.56</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>consistent gets pin</td>
                <td align="right" class='awrc'>18,214</td>
                <td align="right" class='awrc'>5.09</td>
                <td align="right" class='awrc'>728.56</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>consistent gets pin (fastpath)</td>
                <td align="right" class='awrnc'>17,981</td>
                <td align="right" class='awrnc'>5.02</td>
                <td align="right" class='awrnc'>719.24</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>cursor authentications</td>
                <td align="right" class='awrc'>137</td>
                <td align="right" class='awrc'>0.04</td>
                <td align="right" class='awrc'>5.48</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>data blocks consistent reads - undo records applied</td>
                <td align="right" class='awrnc'>28</td>
                <td align="right" class='awrnc'>0.01</td>
                <td align="right" class='awrnc'>1.12</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>db block changes</td>
                <td align="right" class='awrc'>14,603</td>
                <td align="right" class='awrc'>4.08</td>
                <td align="right" class='awrc'>584.12</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>db block gets</td>
                <td align="right" class='awrnc'>14,611</td>
                <td align="right" class='awrnc'>4.08</td>
                <td align="right" class='awrnc'>584.44</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>db block gets from cache</td>
                <td align="right" class='awrc'>14,611</td>
                <td align="right" class='awrc'>4.08</td>
                <td align="right" class='awrc'>584.44</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>db block gets from cache (fastpath)</td>
                <td align="right" class='awrnc'>9,815</td>
                <td align="right" class='awrnc'>2.74</td>
                <td align="right" class='awrnc'>392.60</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>deferred (CURRENT) block cleanout applications</td>
                <td align="right" class='awrc'>556</td>
                <td align="right" class='awrc'>0.16</td>
                <td align="right" class='awrc'>22.24</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>enqueue conversions</td>
                <td align="right" class='awrnc'>8,153</td>
                <td align="right" class='awrnc'>2.28</td>
                <td align="right" class='awrnc'>326.12</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>enqueue releases</td>
                <td align="right" class='awrc'>353,594</td>
                <td align="right" class='awrc'>98.74</td>
                <td align="right" class='awrc'>14,143.76</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>enqueue requests</td>
                <td align="right" class='awrnc'>353,598</td>
                <td align="right" class='awrnc'>98.74</td>
                <td align="right" class='awrnc'>14,143.92</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>enqueue timeouts</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>0.00</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>enqueue waits</td>
                <td align="right" class='awrnc'>9</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>0.36</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>execute count</td>
                <td align="right" class='awrc'>3,522</td>
                <td align="right" class='awrc'>0.98</td>
                <td align="right" class='awrc'>140.88</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>file io service time</td>
                <td align="right" class='awrnc'>1,819</td>
                <td align="right" class='awrnc'>0.51</td>
                <td align="right" class='awrnc'>72.76</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>flashback cache read optimizations for block new</td>
                <td align="right" class='awrc'>22</td>
                <td align="right" class='awrc'>0.01</td>
                <td align="right" class='awrc'>0.88</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>flashback log write bytes</td>
                <td align="right" class='awrnc'>10,379,264</td>
                <td align="right" class='awrnc'>2,898.43</td>
                <td align="right" class='awrnc'>415,170.56</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>flashback log writes</td>
                <td align="right" class='awrc'>62</td>
                <td align="right" class='awrc'>0.02</td>
                <td align="right" class='awrc'>2.48</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>free buffer inspected</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>0.00</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>free buffer requested</td>
                <td align="right" class='awrc'>958</td>
                <td align="right" class='awrc'>0.27</td>
                <td align="right" class='awrc'>38.32</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>heap block compress</td>
                <td align="right" class='awrnc'>15</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>0.60</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>immediate (CR) block cleanout applications</td>
                <td align="right" class='awrc'>9</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>0.36</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>immediate (CURRENT) block cleanout applications</td>
                <td align="right" class='awrnc'>273</td>
                <td align="right" class='awrnc'>0.08</td>
                <td align="right" class='awrnc'>10.92</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>index crx upgrade (positioned)</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>0.00</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>index fast full scans (full)</td>
                <td align="right" class='awrnc'>2</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>0.08</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>index fetch by key</td>
                <td align="right" class='awrc'>1,500</td>
                <td align="right" class='awrc'>0.42</td>
                <td align="right" class='awrc'>60.00</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>index range scans</td>
                <td align="right" class='awrnc'>1,488</td>
                <td align="right" class='awrnc'>0.42</td>
                <td align="right" class='awrnc'>59.52</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>leaf node 90-10 splits</td>
                <td align="right" class='awrc'>3</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>0.12</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>leaf node splits</td>
                <td align="right" class='awrnc'>58</td>
                <td align="right" class='awrnc'>0.02</td>
                <td align="right" class='awrnc'>2.32</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>lob reads</td>
                <td align="right" class='awrc'>281</td>
                <td align="right" class='awrc'>0.08</td>
                <td align="right" class='awrc'>11.24</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>lob writes</td>
                <td align="right" class='awrnc'>268</td>
                <td align="right" class='awrnc'>0.07</td>
                <td align="right" class='awrnc'>10.72</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>lob writes unaligned</td>
                <td align="right" class='awrc'>268</td>
                <td align="right" class='awrc'>0.07</td>
                <td align="right" class='awrc'>10.72</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>logical read bytes from cache</td>
                <td align="right" class='awrnc'>294,912,000</td>
                <td align="right" class='awrnc'>82,354.83</td>
                <td align="right" class='awrnc'>11,796,480.00</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>logons cumulative</td>
                <td align="right" class='awrc'>37</td>
                <td align="right" class='awrc'>0.01</td>
                <td align="right" class='awrc'>1.48</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>max cf enq hold time</td>
                <td align="right" class='awrnc'>158</td>
                <td align="right" class='awrnc'>0.04</td>
                <td align="right" class='awrnc'>6.32</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>messages received</td>
                <td align="right" class='awrc'>891</td>
                <td align="right" class='awrc'>0.25</td>
                <td align="right" class='awrc'>35.64</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>messages sent</td>
                <td align="right" class='awrnc'>891</td>
                <td align="right" class='awrnc'>0.25</td>
                <td align="right" class='awrnc'>35.64</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>min active SCN optimization applied on CR</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>0.00</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>no work - consistent read gets</td>
                <td align="right" class='awrnc'>13,863</td>
                <td align="right" class='awrnc'>3.87</td>
                <td align="right" class='awrnc'>554.52</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>non-idle wait count</td>
                <td align="right" class='awrc'>11,100</td>
                <td align="right" class='awrc'>3.10</td>
                <td align="right" class='awrc'>444.00</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>opened cursors cumulative</td>
                <td align="right" class='awrnc'>2,822</td>
                <td align="right" class='awrnc'>0.79</td>
                <td align="right" class='awrnc'>112.88</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>parse count (describe)</td>
                <td align="right" class='awrc'>12</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>0.48</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>parse count (failures)</td>
                <td align="right" class='awrnc'>6</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>0.24</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>parse count (hard)</td>
                <td align="right" class='awrc'>184</td>
                <td align="right" class='awrc'>0.05</td>
                <td align="right" class='awrc'>7.36</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>parse count (total)</td>
                <td align="right" class='awrnc'>2,215</td>
                <td align="right" class='awrnc'>0.62</td>
                <td align="right" class='awrnc'>88.60</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>parse time cpu</td>
                <td align="right" class='awrc'>9</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>0.36</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>parse time elapsed</td>
                <td align="right" class='awrnc'>23</td>
                <td align="right" class='awrnc'>0.01</td>
                <td align="right" class='awrnc'>0.92</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>physical read IO requests</td>
                <td align="right" class='awrc'>305</td>
                <td align="right" class='awrc'>0.09</td>
                <td align="right" class='awrc'>12.20</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>physical read bytes</td>
                <td align="right" class='awrnc'>6,381,568</td>
                <td align="right" class='awrnc'>1,782.07</td>
                <td align="right" class='awrnc'>255,262.72</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>physical read total IO requests</td>
                <td align="right" class='awrc'>7,759</td>
                <td align="right" class='awrc'>2.17</td>
                <td align="right" class='awrc'>310.36</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>physical read total bytes</td>
                <td align="right" class='awrnc'>125,960,192</td>
                <td align="right" class='awrnc'>35,174.66</td>
                <td align="right" class='awrnc'>5,038,407.68</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>physical read total multi block requests</td>
                <td align="right" class='awrc'>4</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>0.16</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>physical reads</td>
                <td align="right" class='awrnc'>779</td>
                <td align="right" class='awrnc'>0.22</td>
                <td align="right" class='awrnc'>31.16</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>physical reads cache</td>
                <td align="right" class='awrc'>779</td>
                <td align="right" class='awrc'>0.22</td>
                <td align="right" class='awrc'>31.16</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>physical reads cache prefetch</td>
                <td align="right" class='awrnc'>227</td>
                <td align="right" class='awrnc'>0.06</td>
                <td align="right" class='awrnc'>9.08</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>physical reads direct</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>0.00</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>physical reads direct (lob)</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>0.00</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>physical reads for flashback new</td>
                <td align="right" class='awrc'>224</td>
                <td align="right" class='awrc'>0.06</td>
                <td align="right" class='awrc'>8.96</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>physical write IO requests</td>
                <td align="right" class='awrnc'>663</td>
                <td align="right" class='awrnc'>0.19</td>
                <td align="right" class='awrnc'>26.52</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>physical write bytes</td>
                <td align="right" class='awrc'>10,657,792</td>
                <td align="right" class='awrc'>2,976.21</td>
                <td align="right" class='awrc'>426,311.68</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>physical write total IO requests</td>
                <td align="right" class='awrnc'>3,451</td>
                <td align="right" class='awrnc'>0.96</td>
                <td align="right" class='awrnc'>138.04</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>physical write total bytes</td>
                <td align="right" class='awrc'>66,567,680</td>
                <td align="right" class='awrc'>18,589.17</td>
                <td align="right" class='awrc'>2,662,707.20</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>physical write total multi block requests</td>
                <td align="right" class='awrnc'>46</td>
                <td align="right" class='awrnc'>0.01</td>
                <td align="right" class='awrnc'>1.84</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>physical writes</td>
                <td align="right" class='awrc'>1,301</td>
                <td align="right" class='awrc'>0.36</td>
                <td align="right" class='awrc'>52.04</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>physical writes direct</td>
                <td align="right" class='awrnc'>33</td>
                <td align="right" class='awrnc'>0.01</td>
                <td align="right" class='awrnc'>1.32</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>physical writes direct (lob)</td>
                <td align="right" class='awrc'>33</td>
                <td align="right" class='awrc'>0.01</td>
                <td align="right" class='awrc'>1.32</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>physical writes from cache</td>
                <td align="right" class='awrnc'>1,268</td>
                <td align="right" class='awrnc'>0.35</td>
                <td align="right" class='awrnc'>50.72</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>physical writes non checkpoint</td>
                <td align="right" class='awrc'>742</td>
                <td align="right" class='awrc'>0.21</td>
                <td align="right" class='awrc'>29.68</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>pinned cursors current</td>
                <td align="right" class='awrnc'>3</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>0.12</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>process last non-idle time</td>
                <td align="right" class='awrc'>3,581</td>
                <td align="right" class='awrc'>1.00</td>
                <td align="right" class='awrc'>143.24</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>recovery blocks read</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>0.00</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>recursive calls</td>
                <td align="right" class='awrc'>45,837</td>
                <td align="right" class='awrc'>12.80</td>
                <td align="right" class='awrc'>1,833.48</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>recursive cpu usage</td>
                <td align="right" class='awrnc'>189</td>
                <td align="right" class='awrnc'>0.05</td>
                <td align="right" class='awrnc'>7.56</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>redo KB read</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>0.00</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>redo blocks checksummed by FG (exclusive)</td>
                <td align="right" class='awrnc'>4,841</td>
                <td align="right" class='awrnc'>1.35</td>
                <td align="right" class='awrnc'>193.64</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>redo blocks read for recovery</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>0.00</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>redo blocks written</td>
                <td align="right" class='awrnc'>10,191</td>
                <td align="right" class='awrnc'>2.85</td>
                <td align="right" class='awrnc'>407.64</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>redo entries</td>
                <td align="right" class='awrc'>8,222</td>
                <td align="right" class='awrc'>2.30</td>
                <td align="right" class='awrc'>328.88</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>redo k-bytes read for recovery</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>0.00</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>redo size</td>
                <td align="right" class='awrc'>4,468,872</td>
                <td align="right" class='awrc'>1,247.94</td>
                <td align="right" class='awrc'>178,754.88</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>redo synch long waits</td>
                <td align="right" class='awrnc'>3</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>0.12</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>redo synch time</td>
                <td align="right" class='awrc'>34</td>
                <td align="right" class='awrc'>0.01</td>
                <td align="right" class='awrc'>1.36</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>redo synch time (usec)</td>
                <td align="right" class='awrnc'>336,956</td>
                <td align="right" class='awrnc'>94.10</td>
                <td align="right" class='awrnc'>13,478.24</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>redo synch time overhead (usec)</td>
                <td align="right" class='awrc'>119,454</td>
                <td align="right" class='awrc'>33.36</td>
                <td align="right" class='awrc'>4,778.16</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>redo synch time overhead count (  2ms)</td>
                <td align="right" class='awrnc'>21</td>
                <td align="right" class='awrnc'>0.01</td>
                <td align="right" class='awrnc'>0.84</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>redo synch time overhead count (  8ms)</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>0.00</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>redo synch time overhead count ( 32ms)</td>
                <td align="right" class='awrnc'>2</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>0.08</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>redo synch time overhead count (128ms)</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>0.04</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>redo synch writes</td>
                <td align="right" class='awrnc'>29</td>
                <td align="right" class='awrnc'>0.01</td>
                <td align="right" class='awrnc'>1.16</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>redo wastage</td>
                <td align="right" class='awrc'>56,180</td>
                <td align="right" class='awrc'>15.69</td>
                <td align="right" class='awrc'>2,247.20</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>redo write active strands</td>
                <td align="right" class='awrnc'>195</td>
                <td align="right" class='awrnc'>0.05</td>
                <td align="right" class='awrnc'>7.80</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>redo write finish time</td>
                <td align="right" class='awrc'>1,436,844</td>
                <td align="right" class='awrc'>401.24</td>
                <td align="right" class='awrc'>57,473.76</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>redo write gather time</td>
                <td align="right" class='awrnc'>22,132</td>
                <td align="right" class='awrnc'>6.18</td>
                <td align="right" class='awrnc'>885.28</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>redo write info find</td>
                <td align="right" class='awrc'>25</td>
                <td align="right" class='awrc'>0.01</td>
                <td align="right" class='awrc'>1.00</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>redo write info find fail</td>
                <td align="right" class='awrnc'>1</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>0.04</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>redo write schedule time</td>
                <td align="right" class='awrc'>22,556</td>
                <td align="right" class='awrc'>6.30</td>
                <td align="right" class='awrc'>902.24</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>redo write size count (   4KB)</td>
                <td align="right" class='awrnc'>136</td>
                <td align="right" class='awrnc'>0.04</td>
                <td align="right" class='awrnc'>5.44</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>redo write size count (   8KB)</td>
                <td align="right" class='awrc'>22</td>
                <td align="right" class='awrc'>0.01</td>
                <td align="right" class='awrc'>0.88</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>redo write size count (  16KB)</td>
                <td align="right" class='awrnc'>7</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>0.28</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>redo write size count (  32KB)</td>
                <td align="right" class='awrc'>10</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>0.40</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>redo write size count ( 128KB)</td>
                <td align="right" class='awrnc'>11</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>0.44</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>redo write size count ( 256KB)</td>
                <td align="right" class='awrc'>3</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>0.12</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>redo write size count ( 512KB)</td>
                <td align="right" class='awrnc'>3</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>0.12</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>redo write size count (1024KB)</td>
                <td align="right" class='awrc'>3</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>0.12</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>redo write size count (inf)</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>0.00</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>redo write time</td>
                <td align="right" class='awrc'>143</td>
                <td align="right" class='awrc'>0.04</td>
                <td align="right" class='awrc'>5.72</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>redo write time (usec)</td>
                <td align="right" class='awrnc'>1,437,108</td>
                <td align="right" class='awrnc'>401.32</td>
                <td align="right" class='awrnc'>57,484.32</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>redo write total time</td>
                <td align="right" class='awrc'>1,439,067</td>
                <td align="right" class='awrc'>401.86</td>
                <td align="right" class='awrc'>57,562.68</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>redo writes</td>
                <td align="right" class='awrnc'>195</td>
                <td align="right" class='awrnc'>0.05</td>
                <td align="right" class='awrnc'>7.80</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>rollback changes - undo records applied</td>
                <td align="right" class='awrc'>2</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>0.08</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>rollbacks only - consistent read gets</td>
                <td align="right" class='awrnc'>13</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>0.52</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>rows fetched via callback</td>
                <td align="right" class='awrc'>651</td>
                <td align="right" class='awrc'>0.18</td>
                <td align="right" class='awrc'>26.04</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>securefile allocation bytes</td>
                <td align="right" class='awrnc'>270,336</td>
                <td align="right" class='awrnc'>75.49</td>
                <td align="right" class='awrnc'>10,813.44</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>securefile allocation chunks</td>
                <td align="right" class='awrc'>12</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>0.48</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>securefile bytes non-transformed</td>
                <td align="right" class='awrnc'>232,698</td>
                <td align="right" class='awrnc'>64.98</td>
                <td align="right" class='awrnc'>9,307.92</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>securefile direct read bytes</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>0.00</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>securefile direct read ops</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>0.00</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>securefile direct write bytes</td>
                <td align="right" class='awrc'>270,336</td>
                <td align="right" class='awrc'>75.49</td>
                <td align="right" class='awrc'>10,813.44</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>securefile direct write ops</td>
                <td align="right" class='awrnc'>12</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>0.48</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>securefile number of non-transformed flushes</td>
                <td align="right" class='awrc'>33</td>
                <td align="right" class='awrc'>0.01</td>
                <td align="right" class='awrc'>1.32</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>segment chunks allocation from dispenser</td>
                <td align="right" class='awrnc'>12</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>0.48</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>segment dispenser allocations</td>
                <td align="right" class='awrc'>11</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>0.44</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>segment dispenser load tasks</td>
                <td align="right" class='awrnc'>1</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>0.04</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>segment prealloc ops</td>
                <td align="right" class='awrc'>11</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>0.44</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>segment prealloc tasks</td>
                <td align="right" class='awrnc'>8</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>0.32</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>segment prealloc time (ms)</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>0.00</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>segment prealloc ufs2cfs bytes</td>
                <td align="right" class='awrnc'>8,192</td>
                <td align="right" class='awrnc'>2.29</td>
                <td align="right" class='awrnc'>327.68</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>session connect time</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>0.00</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>session cursor cache hits</td>
                <td align="right" class='awrnc'>1,998</td>
                <td align="right" class='awrnc'>0.56</td>
                <td align="right" class='awrnc'>79.92</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>session logical reads</td>
                <td align="right" class='awrc'>36,000</td>
                <td align="right" class='awrc'>10.05</td>
                <td align="right" class='awrc'>1,440.00</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>shared hash latch upgrades - no wait</td>
                <td align="right" class='awrnc'>118</td>
                <td align="right" class='awrnc'>0.03</td>
                <td align="right" class='awrnc'>4.72</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>shared io pool buffer get success</td>
                <td align="right" class='awrc'>11</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>0.44</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>sorts (memory)</td>
                <td align="right" class='awrnc'>651</td>
                <td align="right" class='awrnc'>0.18</td>
                <td align="right" class='awrnc'>26.04</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>sorts (rows)</td>
                <td align="right" class='awrc'>32,839</td>
                <td align="right" class='awrc'>9.17</td>
                <td align="right" class='awrc'>1,313.56</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>sql area evicted</td>
                <td align="right" class='awrnc'>162</td>
                <td align="right" class='awrnc'>0.05</td>
                <td align="right" class='awrnc'>6.48</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>sql area purged</td>
                <td align="right" class='awrc'>11</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>0.44</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>switch current caused by our pin</td>
                <td align="right" class='awrnc'>38</td>
                <td align="right" class='awrnc'>0.01</td>
                <td align="right" class='awrnc'>1.52</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>switch current to new buffer</td>
                <td align="right" class='awrc'>38</td>
                <td align="right" class='awrc'>0.01</td>
                <td align="right" class='awrc'>1.52</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>table fetch by rowid</td>
                <td align="right" class='awrnc'>4,528</td>
                <td align="right" class='awrnc'>1.26</td>
                <td align="right" class='awrnc'>181.12</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>table fetch continued row</td>
                <td align="right" class='awrc'>37</td>
                <td align="right" class='awrc'>0.01</td>
                <td align="right" class='awrc'>1.48</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>table scan blocks gotten</td>
                <td align="right" class='awrnc'>10,427</td>
                <td align="right" class='awrnc'>2.91</td>
                <td align="right" class='awrnc'>417.08</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>table scan disk non-IMC rows gotten</td>
                <td align="right" class='awrc'>204,316</td>
                <td align="right" class='awrc'>57.06</td>
                <td align="right" class='awrc'>8,172.64</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>table scan rows gotten</td>
                <td align="right" class='awrnc'>204,321</td>
                <td align="right" class='awrnc'>57.06</td>
                <td align="right" class='awrnc'>8,172.84</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>table scans (long tables)</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>0.00</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>table scans (rowid ranges)</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>0.00</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>table scans (short tables)</td>
                <td align="right" class='awrc'>563</td>
                <td align="right" class='awrc'>0.16</td>
                <td align="right" class='awrc'>22.52</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>total cf enq hold time</td>
                <td align="right" class='awrnc'>3,169</td>
                <td align="right" class='awrnc'>0.88</td>
                <td align="right" class='awrnc'>126.76</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>total number of cf enq holders</td>
                <td align="right" class='awrc'>83</td>
                <td align="right" class='awrc'>0.02</td>
                <td align="right" class='awrc'>3.32</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>total number of times SMON posted</td>
                <td align="right" class='awrnc'>4</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>0.16</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>transaction rollbacks</td>
                <td align="right" class='awrc'>29</td>
                <td align="right" class='awrc'>0.01</td>
                <td align="right" class='awrc'>1.16</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>undo blocks prefetched</td>
                <td align="right" class='awrnc'>255</td>
                <td align="right" class='awrnc'>0.07</td>
                <td align="right" class='awrnc'>10.20</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>undo change vector size</td>
                <td align="right" class='awrc'>1,396,908</td>
                <td align="right" class='awrc'>390.09</td>
                <td align="right" class='awrc'>55,876.32</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>user calls</td>
                <td align="right" class='awrnc'>138</td>
                <td align="right" class='awrnc'>0.04</td>
                <td align="right" class='awrnc'>5.52</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>user commits</td>
                <td align="right" class='awrc'>25</td>
                <td align="right" class='awrc'>0.01</td>
                <td align="right" class='awrc'>1.00</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>user logons cumulative</td>
                <td align="right" class='awrnc'>1</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>0.04</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>user logouts cumulative</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>0.00</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>workarea executions - optimal</td>
                <td align="right" class='awrnc'>609</td>
                <td align="right" class='awrnc'>0.17</td>
                <td align="right" class='awrnc'>24.36</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>write clones created in background</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>0.00</td>
            </tr>
        </table>
        <p/>
        <hr align="left" width="20%"/>
        <p/>
        <a class="awr" href="#23">Back to Instance Activity Statistics</a>
        <br/>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <a class="awr" name="1300"></a>
        <h3 class="awr">Instance Activity Stats - Absolute Values</h3>
        <ul>
            <li class="awr">Statistics with absolute values (should not be diffed)</li>
        </ul>
        <table border="0" class="tdiff" summary="This table displays absolute values of instance-related features. For each instance, activity begin value and end value are displayed">
            <tr>
                <th class="awrbg" scope="col">Statistic</th>
                <th class="awrbg" scope="col">Begin Value</th>
                <th class="awrbg" scope="col">End Value</th>
            </tr>
            <tr>
                <td scope="row" class='awrc'>logons current</td>
                <td align="right" class='awrc'>54</td>
                <td align="right" class='awrc'>56</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>opened cursors current</td>
                <td align="right" class='awrnc'>69</td>
                <td align="right" class='awrnc'>78</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>session cursor cache count</td>
                <td align="right" class='awrc'>1,430</td>
                <td align="right" class='awrc'>1,836</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>session pga memory</td>
                <td align="right" class='awrnc'>228,334,352</td>
                <td align="right" class='awrnc'>223,190,000</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>session pga memory max</td>
                <td align="right" class='awrc'>297,426,352</td>
                <td align="right" class='awrc'>305,192,592</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>session uga memory</td>
                <td align="right" class='awrnc'>72,470,672</td>
                <td align="right" class='awrnc'>86,292,528</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>session uga memory max</td>
                <td align="right" class='awrc'>187,383,704</td>
                <td align="right" class='awrc'>233,723,392</td>
            </tr>
        </table>
        <p/>
        <hr align="left" width="20%"/>
        <p/>
        <a class="awr" href="#23">Back to Instance Activity Statistics</a>
        <br/>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <a class="awr" name="1400"></a>
        <h3 class="awr">Instance Activity Stats - Thread Activity</h3>
        <ul>
            <li class="awr">Statistics identified by '(derived)' come from sources other than SYSSTAT</li>
        </ul>
        <table border="0" class="tdiff" summary="This table displays thread activity stats in the instance. For each activity , total number of activity and activity per hour are displayed">
            <tr>
                <th class="awrbg" scope="col">Statistic</th>
                <th class="awrbg" scope="col">Total</th>
                <th class="awrbg" scope="col">per Hour</th>
            </tr>
            <tr>
                <td scope="row" class='awrc'>log switches (derived)</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>0.00</td>
            </tr>
        </table>
        <p/>
        <hr align="left" width="20%"/>
        <p/>
        <a class="awr" href="#23">Back to Instance Activity Statistics</a>
        <br/>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <p/>
        <a class="awr" name="24"></a>
        <h2 class="awr">IO Stats
</h2>
        <ul>
            <li class="awr">
                <a class="awr" href="#8760">IOStat by Function summary</a>
            </li>
            <li class="awr">
                <a class="awr" href="#8770">IOStat by Filetype summary</a>
            </li>
            <li class="awr">
                <a class="awr" href="#8780">IOStat by Function/Filetype summary</a>
            </li>
            <li class="awr">
                <a class="awr" href="#1700">Tablespace IO Stats</a>
            </li>
            <li class="awr">
                <a class="awr" href="#1800">File IO Stats</a>
            </li>
        </ul>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <a class="awr" name="8760"></a>
        <h3 class="awr">IOStat by Function summary</h3>
        <ul>
            <li class="awr">'Data' columns suffixed with M,G,T,P are in multiples of 1024     other columns suffixed with K,M,G,T,P are in multiples of 1000 </li>
            <li class="awr">ordered by (Data Read + Write) desc</li>
        </ul>
        <table border="0" class="tdiff" summary="This table displays the IO Statistics for different functions. IO stats includes amount of reads and writes, requests per second, data per second, wait count and average wait time">
            <tr>
                <th class="awrbg" scope="col">Function Name</th>
                <th class="awrbg" scope="col">Reads: Data</th>
                <th class="awrbg" scope="col">Reqs   per sec</th>
                <th class="awrbg" scope="col">Data   per sec</th>
                <th class="awrbg" scope="col">Writes: Data</th>
                <th class="awrbg" scope="col">Reqs   per sec</th>
                <th class="awrbg" scope="col">Data   per sec</th>
                <th class="awrbg" scope="col">Waits: Count</th>
                <th class="awrbg" scope="col">Avg   Time </th>
            </tr>
            <tr>
                <td scope="row" class='awrc'>Others</td>
                <td align="right" class='awrc'>114M</td>
                <td align="right" class='awrc'>2.06</td>
                <td align="right" class='awrc'>.032M</td>
                <td align="right" class='awrc'>50M</td>
                <td align="right" class='awrc'>0.73</td>
                <td align="right" class='awrc'>.014M</td>
                <td align="right" class='awrc'>9859</td>
                <td align="right" class='awrc'>2.18ms</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>DBWR</td>
                <td align="right" class='awrnc'>0M</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>0M</td>
                <td align="right" class='awrnc'>10M</td>
                <td align="right" class='awrnc'>0.18</td>
                <td align="right" class='awrnc'>.003M</td>
                <td align="right" class='awrnc'>651</td>
                <td align="right" class='awrnc'>.00ns</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>Buffer Cache Reads</td>
                <td align="right" class='awrc'>5M</td>
                <td align="right" class='awrc'>0.08</td>
                <td align="right" class='awrc'>.001M</td>
                <td align="right" class='awrc'>0M</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>0M</td>
                <td align="right" class='awrc'>301</td>
                <td align="right" class='awrc'>1.09ms</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>LGWR</td>
                <td align="right" class='awrnc'>0M</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>0M</td>
                <td align="right" class='awrnc'>5M</td>
                <td align="right" class='awrnc'>0.05</td>
                <td align="right" class='awrnc'>.001M</td>
                <td align="right" class='awrnc'>386</td>
                <td align="right" class='awrnc'>3.56ms</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>Direct Writes</td>
                <td align="right" class='awrc'>0M</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>0M</td>
                <td align="right" class='awrc'>0M</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>0M</td>
                <td align="right" class='awrc'>22</td>
                <td align="right" class='awrc'>90.91us</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>TOTAL:</td>
                <td align="right" class='awrnc'>119M</td>
                <td align="right" class='awrnc'>2.14</td>
                <td align="right" class='awrnc'>.033M</td>
                <td align="right" class='awrnc'>65M</td>
                <td align="right" class='awrnc'>0.96</td>
                <td align="right" class='awrnc'>.018M</td>
                <td align="right" class='awrnc'>11.2K</td>
                <td align="right" class='awrnc'>2.07ms</td>
            </tr>
        </table>
        <p/>
        <hr align="left" width="20%"/>
        <p/>
        <a class="awr" href="#24">Back to IO Stats</a>
        <br/>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <a class="awr" name="8770"></a>
        <h3 class="awr">IOStat by Filetype summary</h3>
        <ul>
            <li class="awr">'Data' columns suffixed with M,G,T,P are in multiples of 1024     other columns suffixed with K,M,G,T,P are in multiples of 1000 </li>
            <li class="awr">Small Read and Large Read are average service times </li>
            <li class="awr">Ordered by (Data Read + Write) desc</li>
        </ul>
        <table border="0" class="tdiff" summary="This table displays IO Statistics for different file types, such as data files, control files, log files and temp files. IO Statistics include amount of reads and writes, requests per second, data per second, wait count and average wait time">
            <tr>
                <th class="awrbg" scope="col">Filetype Name</th>
                <th class="awrbg" scope="col">Reads: Data</th>
                <th class="awrbg" scope="col">Reqs   per sec</th>
                <th class="awrbg" scope="col">Data   per sec</th>
                <th class="awrbg" scope="col">Writes: Data</th>
                <th class="awrbg" scope="col">Reqs   per sec</th>
                <th class="awrbg" scope="col">Data   per sec</th>
                <th class="awrbg" scope="col">Small Read</th>
                <th class="awrbg" scope="col">Large Read</th>
            </tr>
            <tr>
                <td scope="row" class='awrc'>Control File</td>
                <td align="right" class='awrc'>113M</td>
                <td align="right" class='awrc'>2.01</td>
                <td align="right" class='awrc'>.032M</td>
                <td align="right" class='awrc'>39M</td>
                <td align="right" class='awrc'>0.71</td>
                <td align="right" class='awrc'>.011M</td>
                <td align="right" class='awrc'>139.20ns</td>
                <td align="right" class='awrc'>.00ns</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>Data File</td>
                <td align="right" class='awrnc'>7M</td>
                <td align="right" class='awrnc'>0.14</td>
                <td align="right" class='awrnc'>.002M</td>
                <td align="right" class='awrnc'>10M</td>
                <td align="right" class='awrnc'>0.19</td>
                <td align="right" class='awrnc'>.003M</td>
                <td align="right" class='awrnc'>564.42us</td>
                <td align="right" class='awrnc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>Flashback Log</td>
                <td align="right" class='awrc'>0M</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>0M</td>
                <td align="right" class='awrc'>10M</td>
                <td align="right" class='awrc'>0.02</td>
                <td align="right" class='awrc'>.003M</td>
                <td align="right" class='awrc'>.00ns</td>
                <td align="right" class='awrc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>Log File</td>
                <td align="right" class='awrnc'>0M</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>0M</td>
                <td align="right" class='awrnc'>5M</td>
                <td align="right" class='awrnc'>0.05</td>
                <td align="right" class='awrnc'>.001M</td>
                <td align="right" class='awrnc'>&#160;</td>
                <td align="right" class='awrnc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>TOTAL:</td>
                <td align="right" class='awrc'>120M</td>
                <td align="right" class='awrc'>2.14</td>
                <td align="right" class='awrc'>.034M</td>
                <td align="right" class='awrc'>64M</td>
                <td align="right" class='awrc'>0.96</td>
                <td align="right" class='awrc'>.018M</td>
                <td align="right" class='awrc'>36.08us</td>
                <td align="right" class='awrc'>.00ns</td>
            </tr>
        </table>
        <p/>
        <hr align="left" width="20%"/>
        <p/>
        <a class="awr" href="#24">Back to IO Stats</a>
        <br/>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <a class="awr" name="8780"></a>
        <h3 class="awr">IOStat by Function/Filetype summary</h3>
        <ul>
            <li class="awr">'Data' columns suffixed with M,G,T,P are in multiples of 1024     other columns suffixed with K,M,G,T,P are in multiples of 1000 </li>
            <li class="awr">Ordered by (Data Read + Write) desc for each function</li>
        </ul>
        <table border="0" class="tdiff" summary="IOStat by Function/Filetype summary. . 'Data' columns suffixed with M,G,T,P are in multiples of 1024 other columns suffixed with K,M,G,T,P are in multiples of 1000. Ordered by (Data Read + Write) desc for each function">
            <tr>
                <th class="awrbg" scope="col">Function/File Name</th>
                <th class="awrbg" scope="col">Reads: Data</th>
                <th class="awrbg" scope="col">Reqs   per sec</th>
                <th class="awrbg" scope="col">Data   per sec</th>
                <th class="awrbg" scope="col">Writes: Data</th>
                <th class="awrbg" scope="col">Reqs   per sec</th>
                <th class="awrbg" scope="col">Data   per sec</th>
                <th class="awrbg" scope="col">Waits: Count</th>
                <th class="awrbg" scope="col">Avg   Time  </th>
            </tr>
            <tr>
                <td scope="row" class='awrc'>Others
</td>
                <td align="right" class='awrc'>115M</td>
                <td align="right" class='awrc'>2.06</td>
                <td align="right" class='awrc'>.032M</td>
                <td align="right" class='awrc'>50M</td>
                <td align="right" class='awrc'>0.73</td>
                <td align="right" class='awrc'>.014M</td>
                <td align="right" class='awrc'>7259</td>
                <td align="right" class='awrc'>87.35us</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>Others (Control File)
</td>
                <td align="right" class='awrnc'>114M</td>
                <td align="right" class='awrnc'>2.01</td>
                <td align="right" class='awrnc'>.032M</td>
                <td align="right" class='awrnc'>40M</td>
                <td align="right" class='awrnc'>0.71</td>
                <td align="right" class='awrnc'>.011M</td>
                <td align="right" class='awrnc'>7188</td>
                <td align="right" class='awrnc'>3.14us</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>Others (Flashback Log)
</td>
                <td align="right" class='awrc'>0M</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>0M</td>
                <td align="right" class='awrc'>10M</td>
                <td align="right" class='awrc'>0.02</td>
                <td align="right" class='awrc'>.003M</td>
                <td align="right" class='awrc'>65</td>
                <td align="right" class='awrc'>9.41ms</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>Others (Data File)
</td>
                <td align="right" class='awrnc'>1M</td>
                <td align="right" class='awrnc'>0.05</td>
                <td align="right" class='awrnc'>0M</td>
                <td align="right" class='awrnc'>0M</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>0M</td>
                <td align="right" class='awrnc'>6</td>
                <td align="right" class='awrnc'>.00ns</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>DBWR (Data File)
</td>
                <td align="right" class='awrc'>0M</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>0M</td>
                <td align="right" class='awrc'>10M</td>
                <td align="right" class='awrc'>0.18</td>
                <td align="right" class='awrc'>.003M</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>DBWR
</td>
                <td align="right" class='awrnc'>0M</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>0M</td>
                <td align="right" class='awrnc'>10M</td>
                <td align="right" class='awrnc'>0.18</td>
                <td align="right" class='awrnc'>.003M</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>Buffer Cache Reads (Data File)
</td>
                <td align="right" class='awrc'>5M</td>
                <td align="right" class='awrc'>0.08</td>
                <td align="right" class='awrc'>.001M</td>
                <td align="right" class='awrc'>0M</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>0M</td>
                <td align="right" class='awrc'>301</td>
                <td align="right" class='awrc'>1.09ms</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>Buffer Cache Reads
</td>
                <td align="right" class='awrnc'>5M</td>
                <td align="right" class='awrnc'>0.08</td>
                <td align="right" class='awrnc'>.001M</td>
                <td align="right" class='awrnc'>0M</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>0M</td>
                <td align="right" class='awrnc'>301</td>
                <td align="right" class='awrnc'>1.09ms</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>LGWR (Log File)
</td>
                <td align="right" class='awrc'>0M</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>0M</td>
                <td align="right" class='awrc'>5M</td>
                <td align="right" class='awrc'>0.05</td>
                <td align="right" class='awrc'>.001M</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>LGWR
</td>
                <td align="right" class='awrnc'>0M</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>0M</td>
                <td align="right" class='awrnc'>5M</td>
                <td align="right" class='awrnc'>0.05</td>
                <td align="right" class='awrnc'>.001M</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>Direct Writes (Data File)
</td>
                <td align="right" class='awrc'>0M</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>0M</td>
                <td align="right" class='awrc'>0M</td>
                <td align="right" class='awrc'>0.00</td>
                <td align="right" class='awrc'>0M</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>Direct Writes
</td>
                <td align="right" class='awrnc'>0M</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>0M</td>
                <td align="right" class='awrnc'>0M</td>
                <td align="right" class='awrnc'>0.00</td>
                <td align="right" class='awrnc'>0M</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>TOTAL:
</td>
                <td align="right" class='awrc'>120M</td>
                <td align="right" class='awrc'>2.14</td>
                <td align="right" class='awrc'>.034M</td>
                <td align="right" class='awrc'>65M</td>
                <td align="right" class='awrc'>0.96</td>
                <td align="right" class='awrc'>.018M</td>
                <td align="right" class='awrc'>7560</td>
                <td align="right" class='awrc'>127.28us</td>
            </tr>
        </table>
        <p/>
        <hr align="left" width="20%"/>
        <p/>
        <a class="awr" href="#24">Back to IO Stats</a>
        <br/>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <a class="awr" name="1700"></a>
        <h3 class="awr">Tablespace IO Stats</h3>
        <p/>
        No data exists for this section of the report.
<p/>
        <a class="awr" href="#24">Back to IO Stats</a>
        <br/>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <a class="awr" name="1800"></a>
        <h3 class="awr">File IO Stats</h3>
        <p/>
        No data exists for this section of the report.
<p/>
        <a class="awr" href="#24">Back to IO Stats</a>
        <br/>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <p/>
        <a class="awr" name="25"></a>
        <h2 class="awr">Buffer Pool Statistics
</h2>
        <ul>
            <li class="awr">
                <a class="awr" href="#1900">Buffer Pool Statistics</a>
            </li>
            <li class="awr">
                <a class="awr" href="#1910">Checkpoint Activity</a>
            </li>
        </ul>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <a class="awr" name="1900"></a>
        <h3 class="awr">Buffer Pool Statistics</h3>
        <ul>
            <li class="awr">Standard block size Pools  D: default,  K: keep,  R: recycle </li>
            <li class="awr">Default Pools for other block sizes: 2k, 4k, 8k, 16k, 32k</li>
        </ul>
        <table border="0" class="tdiff" summary="This table displays buffer pool statistics for different types of buffers, such as default, keep, and recycle. Statistics include number of buffers, % Pool hit, buffer gets, physical reads, physical writes, free buffer wait, etc.">
            <tr>
                <th class="awrbg" scope="col">P</th>
                <th class="awrbg" scope="col">Number of Buffers</th>
                <th class="awrbg" scope="col">Pool Hit%</th>
                <th class="awrbg" scope="col">Buffer Gets</th>
                <th class="awrbg" scope="col">Physical Reads</th>
                <th class="awrbg" scope="col">Physical Writes</th>
                <th class="awrbg" scope="col">Free Buff Wait</th>
                <th class="awrbg" scope="col">Writ Comp Wait</th>
                <th class="awrbg" scope="col">Buffer Busy Waits</th>
            </tr>
            <tr>
                <td scope="row" class='awrc'>D</td>
                <td align="right" class='awrc'>39,160</td>
                <td align="right" class='awrc'>99</td>
                <td align="right" class='awrc'>35,999</td>
                <td align="right" class='awrc'>538</td>
                <td align="right" class='awrc'>1,268</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>2</td>
            </tr>
        </table>
        <p/>
        <hr align="left" width="20%"/>
        <p/>
        <a class="awr" href="#25">Back to Buffer Pool Statistics</a>
        <br/>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <a class="awr" name="1910"></a>
        <h3 class="awr">Checkpoint Activity</h3>
        <ul>
            <li class="awr">Total Physical Writes:                        1,301</li>
        </ul>
        <table border="0" class="tdiff" summary="This table displays checkpoint activity statistics. Statistics include MTTR writes, log size writes, autotune checkpoint writes, etc.">
            <tr>
                <th class="awrbg" scope="col">MTTR Writes</th>
                <th class="awrbg" scope="col">Log Size Writes</th>
                <th class="awrbg" scope="col">Log Ckpt Writes</th>
                <th class="awrbg" scope="col">Other Settings Writes</th>
                <th class="awrbg" scope="col">Autotune Ckpt Writes</th>
                <th class="awrbg" scope="col">Thread Ckpt Writes</th>
            </tr>
            <tr>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>1,268</td>
                <td align="right" class='awrc'>0</td>
            </tr>
        </table>
        <p/>
        <hr align="left" width="20%"/>
        <p/>
        <a class="awr" href="#25">Back to Buffer Pool Statistics</a>
        <br/>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <p/>
        <a class="awr" name="26"></a>
        <h2 class="awr">Advisory Statistics
</h2>
        <ul>
            <li class="awr">
                <a class="awr" href="#2000">Instance Recovery Stats</a>
            </li>
            <li class="awr">
                <a class="awr" href="#2010">MTTR Advisory</a>
            </li>
            <li class="awr">
                <a class="awr" href="#2100">Buffer Pool Advisory</a>
            </li>
            <li class="awr">
                <a class="awr" href="#2400">PGA Aggr Summary</a>
            </li>
            <li class="awr">
                <a class="awr" href="#2600">PGA Aggr Target Stats</a>
            </li>
            <li class="awr">
                <a class="awr" href="#2700">PGA Aggr Target Histogram</a>
            </li>
            <li class="awr">
                <a class="awr" href="#2800">PGA Memory Advisory</a>
            </li>
            <li class="awr">
                <a class="awr" href="#5500">Shared Pool Advisory</a>
            </li>
            <li class="awr">
                <a class="awr" href="#6900">SGA Target Advisory</a>
            </li>
            <li class="awr">
                <a class="awr" href="#7100">Streams Pool Advisory</a>
            </li>
            <li class="awr">
                <a class="awr" href="#5700">Java Pool Advisory</a>
            </li>
        </ul>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <a class="awr" name="2000"></a>
        <h3 class="awr">Instance Recovery Stats</h3>
        <ul>
            <li class="awr">B: Begin Snapshot,  E: End Snapshot</li>
        </ul>
        <table border="0" class="tdiff" summary="This table displays instance recovery statistics at begin and end snapshot. It displays target MTTR, estimated MTTR, recovery estimated IO per second, redo blocks, target redo blocks, etc.">
            <tr>
                <th class="awrnobg" scope="col"></th>
                <th class="awrbg" scope="col">Targt MTTR  (s) </th>
                <th class="awrbg" scope="col">Estd MTTR (s)</th>
                <th class="awrbg" scope="col">Recovery Estd IOs</th>
                <th class="awrbg" scope="col">Actual  RedoBlks</th>
                <th class="awrbg" scope="col">Target  RedoBlks</th>
                <th class="awrbg" scope="col">Log Sz  RedoBlks</th>
                <th class="awrbg" scope="col">Log Ckpt Timeout RedoBlks</th>
                <th class="awrbg" scope="col">Log Ckpt Interval RedoBlks</th>
                <th class="awrbg" scope="col">Opt Log Sz(M)</th>
                <th class="awrbg" scope="col">Estd RAC Avail Time</th>
            </tr>
            <tr>
                <td scope="row" class='awrc'>B</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>10</td>
                <td align="right" class='awrc'>293</td>
                <td align="right" class='awrc'>1236</td>
                <td align="right" class='awrc'>357</td>
                <td align="right" class='awrc'>663552</td>
                <td align="right" class='awrc'>357</td>
                <td align="right" class='awrc'>&#160;</td>
                <td align="right" class='awrc'>&#160;</td>
                <td align="right" class='awrc'>&#160;</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>E</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>10</td>
                <td align="right" class='awrnc'>303</td>
                <td align="right" class='awrnc'>1101</td>
                <td align="right" class='awrnc'>530</td>
                <td align="right" class='awrnc'>663552</td>
                <td align="right" class='awrnc'>530</td>
                <td align="right" class='awrnc'>&#160;</td>
                <td align="right" class='awrnc'>&#160;</td>
                <td align="right" class='awrnc'>&#160;</td>
            </tr>
        </table>
        <p/>
        <hr align="left" width="20%"/>
        <p/>
        <a class="awr" href="#26">Back to Advisory Statistics</a>
        <br/>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <a class="awr" name="2010"></a>
        <h3 class="awr">MTTR Advisory</h3>
        <p/>
        No data exists for this section of the report.
<p/>
        <a class="awr" href="#26">Back to Advisory Statistics</a>
        <br/>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <a class="awr" name="2100"></a>
        <h3 class="awr">Buffer Pool Advisory</h3>
        <ul>
            <li class="awr">Only rows with estimated physical reads &gt;0 are displayed </li>
            <li class="awr">ordered by Block Size, Buffers For Estimate</li>
        </ul>
        <table border="0" class="tdiff" summary="This table displays MTTR advisory. It displays size for estimate, dirty limit, estimated cache writes, estimated cache write factor, estimated total write, estimated total IO per second, etc.">
            <tr>
                <th class="awrbg" scope="col">P</th>
                <th class="awrbg" scope="col">Size for Est (M)</th>
                <th class="awrbg" scope="col">Size Factor</th>
                <th class="awrbg" scope="col">Buffers (thousands)</th>
                <th class="awrbg" scope="col">Est Phys Read Factor</th>
                <th class="awrbg" scope="col">Estimated Phys Reads (thousands)</th>
                <th class="awrbg" scope="col">Est Phys Read Time</th>
                <th class="awrbg" scope="col">Est %DBtime for Rds</th>
            </tr>
            <tr>
                <td class='awrc'>D</td>
                <td align="right" class='awrc'>32</td>
                <td align="right" class='awrc'>0.10</td>
                <td align="right" class='awrc'>4</td>
                <td align="right" class='awrc'>1.82</td>
                <td align="right" class='awrc'>25</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" class='awrc'>16.00</td>
            </tr>
            <tr>
                <td class='awrnc'>D</td>
                <td align="right" class='awrnc'>64</td>
                <td align="right" class='awrnc'>0.20</td>
                <td align="right" class='awrnc'>8</td>
                <td align="right" class='awrnc'>1.28</td>
                <td align="right" class='awrnc'>17</td>
                <td align="right" class='awrnc'>1</td>
                <td align="right" class='awrnc'>10.00</td>
            </tr>
            <tr>
                <td class='awrc'>D</td>
                <td align="right" class='awrc'>96</td>
                <td align="right" class='awrc'>0.30</td>
                <td align="right" class='awrc'>12</td>
                <td align="right" class='awrc'>1.00</td>
                <td align="right" class='awrc'>14</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" class='awrc'>7.00</td>
            </tr>
            <tr>
                <td class='awrnc'>D</td>
                <td align="right" class='awrnc'>128</td>
                <td align="right" class='awrnc'>0.40</td>
                <td align="right" class='awrnc'>16</td>
                <td align="right" class='awrnc'>1.00</td>
                <td align="right" class='awrnc'>14</td>
                <td align="right" class='awrnc'>1</td>
                <td align="right" class='awrnc'>7.00</td>
            </tr>
            <tr>
                <td class='awrc'>D</td>
                <td align="right" class='awrc'>160</td>
                <td align="right" class='awrc'>0.50</td>
                <td align="right" class='awrc'>20</td>
                <td align="right" class='awrc'>1.00</td>
                <td align="right" class='awrc'>14</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" class='awrc'>7.00</td>
            </tr>
            <tr>
                <td class='awrnc'>D</td>
                <td align="right" class='awrnc'>192</td>
                <td align="right" class='awrnc'>0.60</td>
                <td align="right" class='awrnc'>23</td>
                <td align="right" class='awrnc'>1.00</td>
                <td align="right" class='awrnc'>14</td>
                <td align="right" class='awrnc'>1</td>
                <td align="right" class='awrnc'>7.00</td>
            </tr>
            <tr>
                <td class='awrc'>D</td>
                <td align="right" class='awrc'>224</td>
                <td align="right" class='awrc'>0.70</td>
                <td align="right" class='awrc'>27</td>
                <td align="right" class='awrc'>1.00</td>
                <td align="right" class='awrc'>14</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" class='awrc'>7.00</td>
            </tr>
            <tr>
                <td class='awrnc'>D</td>
                <td align="right" class='awrnc'>256</td>
                <td align="right" class='awrnc'>0.80</td>
                <td align="right" class='awrnc'>31</td>
                <td align="right" class='awrnc'>1.00</td>
                <td align="right" class='awrnc'>14</td>
                <td align="right" class='awrnc'>1</td>
                <td align="right" class='awrnc'>7.00</td>
            </tr>
            <tr>
                <td class='awrc'>D</td>
                <td align="right" class='awrc'>288</td>
                <td align="right" class='awrc'>0.90</td>
                <td align="right" class='awrc'>35</td>
                <td align="right" class='awrc'>1.00</td>
                <td align="right" class='awrc'>14</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" class='awrc'>7.00</td>
            </tr>
            <tr>
                <td class='awrnc'>D</td>
                <td align="right" class='awrnc'>320</td>
                <td align="right" class='awrnc'>1.00</td>
                <td align="right" class='awrnc'>39</td>
                <td align="right" class='awrnc'>1.00</td>
                <td align="right" class='awrnc'>14</td>
                <td align="right" class='awrnc'>1</td>
                <td align="right" class='awrnc'>7.00</td>
            </tr>
            <tr>
                <td class='awrc'>D</td>
                <td align="right" class='awrc'>352</td>
                <td align="right" class='awrc'>1.10</td>
                <td align="right" class='awrc'>43</td>
                <td align="right" class='awrc'>1.00</td>
                <td align="right" class='awrc'>14</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" class='awrc'>7.00</td>
            </tr>
            <tr>
                <td class='awrnc'>D</td>
                <td align="right" class='awrnc'>384</td>
                <td align="right" class='awrnc'>1.20</td>
                <td align="right" class='awrnc'>47</td>
                <td align="right"