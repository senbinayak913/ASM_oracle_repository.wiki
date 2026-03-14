# ASH (Active Session History)

ASH collects information about active sessions every second and stores the data for performance analysis.

ASH helps identify what sessions were doing at a specific moment in time.

## Purpose

ASH helps DBAs to analyze:

Real-time performance problems

Session activity

Wait events

SQL execution issues

## How ASH Works

Oracle samples active sessions every second.

Data is stored in memory (V$ACTIVE_SESSION_HISTORY).

Some of this data is written to AWR for historical analysis.

ASH Data Includes

Session ID

SQL ID

Wait events

Blocking session

CPU usage

Object being accessed

## How to genarate ASH report 
go to the location /u01/app/oracle/product/19.0.0/dbhome_1/rdbms/admin

## Login to the database

## Run the ASH report script

<img width="606" height="132" alt="image" src="https://github.com/user-attachments/assets/f07a59d8-ed18-410e-8088-23b0d181df7a" />

## Choose the report format

<img width="552" height="146" alt="image" src="https://github.com/user-attachments/assets/0e058bae-7659-4f35-a6c8-260735505c39" />

## Specify the time frame

<img width="590" height="521" alt="image" src="https://github.com/user-attachments/assets/6e988bb2-31c6-409c-8974-e55389e6fc67" />

## Enter report file name

<img width="778" height="150" alt="image" src="https://github.com/user-attachments/assets/d4dfb029-f2bc-4475-8b34-c88009b85216" />

## Report

<html lang="en">
    <head>
        <title>ASH Report - From 13-Mar-26 11:30:00 To 14-Mar-26 01:11:04</title>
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
        <h1 class="awr">ASH Report For PROD/prod

</h1>
        <p/>
        <table border="1" width="500" summary="This table displays information about the DB/Instance  for which the ASH report is generated.">
            <tr>
                <th class="awrbg" scope="col">DB Name</th>
                <th class="awrbg" scope="col">DB Id</th>
                <th class="awrbg" scope="col">Instance</th>
                <th class="awrbg" scope="col">Inst num</th>
                <th class="awrbg" scope="col">Release</th>
                <th class="awrbg" scope="col">RAC</th>
                <th class="awrbg" scope="col">Host</th>
            </tr>
            <tr>
                <td class='awrnc'>PROD</td>
                <td align="right" class='awrnc'>626857547</td>
                <td class='awrnc'>prod</td>
                <td align="right" class='awrnc'>1</td>
                <td class='awrnc'>19.0.0.0.0</td>
                <td class='awrnc'>NO</td>
                <td class='awrnc'>localhost.localdomain</td>
            </tr>
        </table>
        <p/>
        <p/>
        <table border="1" width="500" summary="This table displays the CPU and memory configuration of the DB/Instance">
            <tr>
                <th class="awrbg" scope="col">CPUs</th>
                <th class="awrbg" scope="col">SGA Size</th>
                <th class="awrbg" scope="col">Buffer Cache</th>
                <th class="awrbg" scope="col">Shared Pool</th>
                <th class="awrbg" scope="col">ASH Buffer Size</th>
                <th class="awrbg" scope="col">In-memory Area Size</th>
            </tr>
            <tr>
                <td align="right" class='awrnc'>1</td>
                <td align="right" class='awrnc'>1,424M (100%)</td>
                <td align="right" class='awrnc'>320M (22.5%)</td>
                <td align="right" class='awrnc'>259M (18.2%)</td>
                <td align="right" class='awrnc'>Not Available</td>
                <td align="right" class='awrnc'>0.0M (0.0%)</td>
            </tr>
        </table>
        <p/>
        <p/>
        <table border="1" width="500" summary="This table displays information about the ASH report  such as begin and end time, sample count">
            <tr>
                <th class="awrnobg" scope="col"></th>
                <th class="awrbg" scope="col">Sample Time</th>
                <th class="awrbg" scope="col">Data Source</th>
            </tr>
            <tr>
                <td class='awrc'>Analysis Begin Time:</td>
                <td align="right" class='awrc'>13-Mar-26 11:30:00</td>
                <td align="center" class='awrc'>
                    DBA_HIST_ACTIVE_SESS_HISTORY<br/>in AWR snapshot 65
                </td>
            </tr>
            <tr>
                <td class='awrnc'>Analysis End Time:</td>
                <td align="right" class='awrnc'>14-Mar-26 01:11:04</td>
                <td align="center" class='awrnc'>
                    DBA_HIST_ACTIVE_SESS_HISTORY<br/>
                    in AWR snapshot 67<br/>+ V$ACTIVE_SESSION_HISTORY
                </td>
            </tr>
            <tr>
                <td class='awrc'>Elapsed Time:</td>
                <td align="right" class='awrc'>821.1 (mins) </td>
                <td align="center" class='awrc'>Missing 601.0 mins (73%) of activity</td>
            </tr>
            <tr>
                <td class='awrnc'>Sample Count:</td>
                <td align="right" class='awrnc'>77</td>
                <td class='awrnc'>&#160;</td>
            </tr>
            <tr>
                <td class='awrc'>Average Active Sessions:</td>
                <td align="right" class='awrc'>0.02</td>
                <td class='awrc'>&#160;</td>
            </tr>
            <tr>
                <td class='awrnc'>Avg. Active Session per CPU:</td>
                <td align="right" class='awrnc'>0.02</td>
                <td class='awrnc'>&#160;</td>
            </tr>
            <tr>
                <td class='awrnc'>Report Target:</td>
                <td align="right" class='awrnc'>None specified</td>
                <td align="center" class='awrnc'>&#160;</td>
            </tr>
        </table>
        <p/>
        <a class="awr" name="top"></a>
        <h2 class="awr">ASH Report
</h2>
        <ul>
            <li class="awr">
                <a class="awr" href="#101">Top Events</a>
            </li>
            <li class="awr">
                <a class="awr" href="#102">Load Profile</a>
            </li>
            <li class="awr">
                <a class="awr" href="#104">Top SQL</a>
            </li>
            <li class="awr">
                <a class="awr" href="#10380">Top PL/SQL</a>
            </li>
            <li class="awr">
                <a class="awr" href="#10390">Top Java</a>
            </li>
            <li class="awr">
                <a class="awr" href="#10391">Top Call Types</a>
            </li>
            <li class="awr">
                <a class="awr" href="#105">Top Sessions</a>
            </li>
            <li class="awr">
                <a class="awr" href="#106">Top Objects/Files/Latches</a>
            </li>
            <li class="awr">
                <a class="awr" href="#10200">Activity Over Time</a>
            </li>
        </ul>
        <br/>
        <a class="awr" href="#top">Back to Top</a>
        <hr/>
        <p/>
        <a class="awr" name="101"></a>
        <h2 class="awr">Top Events
</h2>
        <ul>
            <li class="awr">
                <a class="awr" href="#10010">Top User Events</a>
            </li>
            <li class="awr">
                <a class="awr" href="#10020">Top Background Events</a>
            </li>
            <li class="awr">
                <a class="awr" href="#10030">Top Event P1/P2/P3 Values</a>
            </li>
        </ul>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <a class="awr" name="10010"></a>
        <h3 class="awr">Top User Events</h3>
        <ul></ul>
        <table border="1" summary="This table displays the top user events ">
            <tr>
                <th class="awrbg" scope="col">Event</th>
                <th class="awrbg" scope="col">Event Class</th>
                <th class="awrbg" scope="col">% Event</th>
                <th class="awrbg" scope="col">Avg Active Sessions</th>
            </tr>
            <tr>
                <td scope="row" class='awrc'>CPU + Wait for CPU</td>
                <td class='awrc'>CPU</td>
                <td align="right" class='awrc'>1.30</td>
                <td align="right" class='awrc'>0.00</td>
            </tr>
        </table>
        <p/>
        <a class="awr" href="#101">Back to Top Events</a>
        <br/>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <a class="awr" name="10020"></a>
        <h3 class="awr">Top Background Events</h3>
        <ul></ul>
        <table border="1" summary="Top Background Events">
            <tr>
                <th class="awrbg" scope="col">Event</th>
                <th class="awrbg" scope="col">Event Class</th>
                <th class="awrbg" scope="col">% Activity</th>
                <th class="awrbg" scope="col">Avg Active Sessions</th>
            </tr>
            <tr>
                <td scope="row" class='awrc'>CPU + Wait for CPU</td>
                <td class='awrc'>CPU</td>
                <td align="right" class='awrc'>81.82</td>
                <td align="right" class='awrc'>0.01</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>db file sequential read</td>
                <td class='awrnc'>User I/O</td>
                <td align="right" class='awrnc'>3.90</td>
                <td align="right" class='awrnc'>0.00</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>db file async I/O submit</td>
                <td class='awrc'>System I/O</td>
                <td align="right" class='awrc'>2.60</td>
                <td align="right" class='awrc'>0.00</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>flashback log file write</td>
                <td class='awrnc'>System I/O</td>
                <td align="right" class='awrnc'>2.60</td>
                <td align="right" class='awrnc'>0.00</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>enq: PR - contention</td>
                <td class='awrc'>Other</td>
                <td align="right" class='awrc'>1.30</td>
                <td align="right" class='awrc'>0.00</td>
            </tr>
        </table>
        <p/>
        <a class="awr" href="#101">Back to Top Events</a>
        <br/>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <a class="awr" name="10030"></a>
        <h3 class="awr">Top Event P1/P2/P3 Values</h3>
        <ul></ul>
        <table border="1" summary="Top Event P1/P2/P3 Values">
            <tr>
                <th class="awrbg" scope="col">Event</th>
                <th class="awrbg" scope="col">% Event</th>
                <th class="awrbg" scope="col">P1 Value, P2 Value, P3 Value</th>
                <th class="awrbg" scope="col">% Activity</th>
                <th class="awrbg" scope="col">Parameter 1</th>
                <th class="awrbg" scope="col">Parameter 2</th>
                <th class="awrbg" scope="col">Parameter 3</th>
            </tr>
            <tr>
                <td scope="row" class='awrc'>db file sequential read</td>
                <td align="right" class='awrc'>3.90</td>
                <td align="right" class='awrc'>&quot;1 &quot;,&quot;109594 &quot;,&quot;1 &quot;</td>
                <td align="right" class='awrc'>1.30</td>
                <td class='awrc'>file#</td>
                <td class='awrc'>block#</td>
                <td class='awrc'>blocks</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>
                    <div class="hidden">db file sequential read</div>
                </td>
                <td align="right" class='awrnc'>
                    <div class="hidden">3.8961038961038961038961038961038961039</div>
                </td>
                <td align="right" class='awrnc'>&quot;3 &quot;,&quot;63868 &quot;,&quot;2 &quot;</td>
                <td align="right" class='awrnc'>1.30</td>
                <td class='awrnc'>
                    <div class="hidden">file#</div>
                </td>
                <td class='awrnc'>
                    <div class="hidden">block#</div>
                </td>
                <td class='awrnc'>
                    <div class="hidden">blocks</div>
                </td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>
                    <div class="hidden">db file sequential read</div>
                </td>
                <td align="right" class='awrc'>
                    <div class="hidden">3.8961038961038961038961038961038961039</div>
                </td>
                <td align="right" class='awrc'>&quot;3 &quot;,&quot;66678 &quot;,&quot;1 &quot;</td>
                <td align="right" class='awrc'>1.30</td>
                <td class='awrc'>
                    <div class="hidden">file#</div>
                </td>
                <td class='awrc'>
                    <div class="hidden">block#</div>
                </td>
                <td class='awrc'>
                    <div class="hidden">blocks</div>
                </td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>db file async I/O submit</td>
                <td align="right" class='awrnc'>2.60</td>
                <td align="right" class='awrnc'>&quot;1 &quot;,&quot;0 &quot;,&quot;0 &quot;</td>
                <td align="right" class='awrnc'>2.60</td>
                <td class='awrnc'>requests</td>
                <td class='awrnc'>interrupt</td>
                <td class='awrnc'>timeout</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>flashback log file write</td>
                <td align="right" class='awrc'>2.60</td>
                <td align="right" class='awrc'>&quot;3 &quot;,&quot;7272 &quot;,&quot;1048576 &quot;</td>
                <td align="right" class='awrc'>1.30</td>
                <td class='awrc'>log#</td>
                <td class='awrc'>block#</td>
                <td class='awrc'>Bytes</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>
                    <div class="hidden">flashback log file write</div>
                </td>
                <td align="right" class='awrnc'>
                    <div class="hidden">2.5974025974025974025974025974025974026</div>
                </td>
                <td align="right" class='awrnc'>&quot;3 &quot;,&quot;8823 &quot;,&quot;114688 &quot;</td>
                <td align="right" class='awrnc'>1.30</td>
                <td class='awrnc'>
                    <div class="hidden">log#</div>
                </td>
                <td class='awrnc'>
                    <div class="hidden">block#</div>
                </td>
                <td class='awrnc'>
                    <div class="hidden">Bytes</div>
                </td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>enq: PR - contention</td>
                <td align="right" class='awrc'>1.30</td>
                <td align="right" class='awrc'>&quot;1347551238 &quot;,&quot;0 &quot;,&quot;0 &quot;</td>
                <td align="right" class='awrc'>1.30</td>
                <td class='awrc'>name|mode</td>
                <td class='awrc'>type</td>
                <td class='awrc'>dtp</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>log file parallel write</td>
                <td align="right" class='awrnc'>1.30</td>
                <td align="right" class='awrnc'>&quot;1 &quot;,&quot;14 &quot;,&quot;1 &quot;</td>
                <td align="right" class='awrnc'>1.30</td>
                <td class='awrnc'>files</td>
                <td class='awrnc'>blocks</td>
                <td class='awrnc'>requests</td>
            </tr>
        </table>
        <p/>
        <a class="awr" href="#101">Back to Top Events</a>
        <br/>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <p/>
        <a class="awr" name="102"></a>
        <h2 class="awr">Load Profile
</h2>
        <ul>
            <li class="awr">
                <a class="awr" href="#10392">Top Containers</a>
            </li>
            <li class="awr">
                <a class="awr" href="#10100">Top Service/Module</a>
            </li>
            <li class="awr">
                <a class="awr" href="#10110">Top Client IDs</a>
            </li>
            <li class="awr">
                <a class="awr" href="#10120">Top SQL Command Types</a>
            </li>
            <li class="awr">
                <a class="awr" href="#10130">Top Phases of Execution</a>
            </li>
        </ul>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <a class="awr" name="10392"></a>
        <h3 class="awr">Top Containers</h3>
        <ul></ul>
        <table border="1" summary="Top Containers">
            <tr>
                <th class="awrbg" scope="col">Container Name</th>
                <th class="awrbg" scope="col">Count</th>
                <th class="awrbg" scope="col">% Activity</th>
                <th class="awrbg" scope="col">Avg Active Sessions</th>
            </tr>
            <tr>
                <td scope="row" class='awrc'>prod</td>
                <td align="right" class='awrc'>77</td>
                <td align="right" class='awrc'>100.00</td>
                <td align="right" class='awrc'>0.02</td>
            </tr>
        </table>
        <p/>
        <a class="awr" href="#102">Back to Load Profile</a>
        <br/>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <a class="awr" name="10100"></a>
        <h3 class="awr">Top Service/Module</h3>
        <ul></ul>
        <table border="1" summary="Top Service/Module">
            <tr>
                <th class="awrbg" scope="col">Service</th>
                <th class="awrbg" scope="col">Module</th>
                <th class="awrbg" scope="col">% Activity</th>
                <th class="awrbg" scope="col">Action</th>
                <th class="awrbg" scope="col">% Action</th>
            </tr>
            <tr>
                <td class='awrc'>SYS$BACKGROUND</td>
                <td class='awrc'>UNNAMED</td>
                <td align="right" class='awrc'>80.52</td>
                <td class='awrc'>UNNAMED</td>
                <td align="right" class='awrc'>80.52</td>
            </tr>
            <tr>
                <td class='awrnc'>
                    <div class="hidden">SYS$BACKGROUND</div>
                </td>
                <td class='awrnc'>MMON_SLAVE</td>
                <td align="right" class='awrnc'>9.09</td>
                <td class='awrnc'>Automatic Report Flush</td>
                <td align="right" class='awrnc'>2.60</td>
            </tr>
            <tr>
                <td class='awrc'>
                    <div class="hidden">SYS$BACKGROUND</div>
                </td>
                <td class='awrc'>
                    <div class="hidden">MMON_SLAVE</div>
                </td>
                <td align="right" class='awrc'>
                    <div class="hidden">9.09090909090909090909090909090909090909</div>
                </td>
                <td class='awrc'>Monitor FRA Space</td>
                <td align="right" class='awrc'>2.60</td>
            </tr>
            <tr>
                <td class='awrnc'>
                    <div class="hidden">SYS$BACKGROUND</div>
                </td>
                <td class='awrnc'>
                    <div class="hidden">MMON_SLAVE</div>
                </td>
                <td align="right" class='awrnc'>
                    <div class="hidden">9.09090909090909090909090909090909090909</div>
                </td>
                <td class='awrnc'>Auto-Flush Slave Action</td>
                <td align="right" class='awrnc'>1.30</td>
            </tr>
            <tr>
                <td class='awrc'>SYS$USERS</td>
                <td class='awrc'>DBMS_SCHEDULER</td>
                <td align="right" class='awrc'>9.09</td>
                <td class='awrc'>ORA$AT_OS_OPT_SY_364</td>
                <td align="right" class='awrc'>5.19</td>
            </tr>
            <tr>
                <td class='awrnc'>
                    <div class="hidden">SYS$USERS</div>
                </td>
                <td class='awrnc'>
                    <div class="hidden">DBMS_SCHEDULER</div>
                </td>
                <td align="right" class='awrnc'>
                    <div class="hidden">9.09090909090909090909090909090909090909</div>
                </td>
                <td class='awrnc'>ORA$AT_SQ_SQL_SW_366</td>
                <td align="right" class='awrnc'>2.60</td>
            </tr>
            <tr>
                <td class='awrc'>
                    <div class="hidden">SYS$USERS</div>
                </td>
                <td class='awrc'>
                    <div class="hidden">DBMS_SCHEDULER</div>
                </td>
                <td align="right" class='awrc'>
                    <div class="hidden">9.09090909090909090909090909090909090909</div>
                </td>
                <td class='awrc'>CLEANUP_TRANSIENT_PKG</td>
                <td align="right" class='awrc'>1.30</td>
            </tr>
            <tr>
                <td class='awrnc'>
                    <div class="hidden">SYS$USERS</div>
                </td>
                <td class='awrnc'>sqlplus@localhost.localdomain (TNS V1-V3)</td>
                <td align="right" class='awrnc'>1.30</td>
                <td class='awrnc'>UNNAMED</td>
                <td align="right" class='awrnc'>1.30</td>
            </tr>
        </table>
        <p/>
        <a class="awr" href="#102">Back to Load Profile</a>
        <br/>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <a class="awr" name="10110"></a>
        <h3 class="awr">Top Client IDs</h3>
        <p/>
        No data exists for this section of the report.
<p/>
        <a class="awr" href="#102">Back to Load Profile</a>
        <br/>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <a class="awr" name="10120"></a>
        <h3 class="awr">Top SQL Command Types</h3>
        <ul>
            <li class="awr">'Distinct SQLIDs' is the count of the distinct number of SQLIDs       with the given SQL Command Type found over all the ASH samples       in the analysis period</li>
        </ul>
        <table border="1" summary="Top SQL Command Types. . 'Distinct SQLIDs' is the count of the distinct number of SQLIDs with the given SQL Command Type found over all the ASH samples in the analysis period">
            <tr>
                <th class="awrbg" scope="col">SQL Command Type</th>
                <th class="awrbg" scope="col">Distinct SQLIDs</th>
                <th class="awrbg" scope="col">% Activity</th>
                <th class="awrbg" scope="col">Avg Active Sessions</th>
            </tr>
            <tr>
                <td scope="row" class='awrc'>SELECT</td>
                <td align="right" class='awrc'>10</td>
                <td align="right" class='awrc'>14.29</td>
                <td align="right" class='awrc'>0.00</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>INSERT</td>
                <td align="right" class='awrnc'>2</td>
                <td align="right" class='awrnc'>2.60</td>
                <td align="right" class='awrnc'>0.00</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>DELETE</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" class='awrc'>1.30</td>
                <td align="right" class='awrc'>0.00</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>PL/SQL EXECUTE</td>
                <td align="right" class='awrnc'>1</td>
                <td align="right" class='awrnc'>1.30</td>
                <td align="right" class='awrnc'>0.00</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>CALL METHOD</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" class='awrc'>1.30</td>
                <td align="right" class='awrc'>0.00</td>
            </tr>
        </table>
        <p/>
        <a class="awr" href="#102">Back to Load Profile</a>
        <br/>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <a class="awr" name="10130"></a>
        <h3 class="awr">Top Phases of Execution</h3>
        <ul></ul>
        <table border="1" summary="Top Phases of Execution">
            <tr>
                <th class="awrbg" scope="col">Phase of Execution</th>
                <th class="awrbg" scope="col">% Activity</th>
                <th class="awrbg" scope="col">Avg Active Sessions</th>
            </tr>
            <tr>
                <td scope="row" class='awrc'>Hard Parse</td>
                <td align="right" class='awrc'>1.30</td>
                <td align="right" class='awrc'>0.00</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>Parse</td>
                <td align="right" class='awrnc'>1.30</td>
                <td align="right" class='awrnc'>0.00</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>SQL Execution</td>
                <td align="right" class='awrc'>1.30</td>
                <td align="right" class='awrc'>0.00</td>
            </tr>
        </table>
        <p/>
        <a class="awr" href="#102">Back to Load Profile</a>
        <br/>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <p/>
        <a class="awr" name="104"></a>
        <h2 class="awr">Top SQL
</h2>
        <ul>
            <li class="awr">
                <a class="awr" href="#10300">Top SQL with Top Events</a>
            </li>
            <li class="awr">
                <a class="awr" href="#10305">Top SQL with Top Row Sources</a>
            </li>
            <li class="awr">
                <a class="awr" href="#10370">Top SQL using literals</a>
            </li>
            <li class="awr">
                <a class="awr" href="#10375">Top Parsing Module/Action</a>
            </li>
            <li class="awr">
                <a class="awr" href="#99997">Complete List of SQL Text</a>
            </li>
        </ul>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <a class="awr" name="10300"></a>
        <h3 class="awr">Top SQL with Top Events</h3>
        <ul></ul>
        <table border="1" summary="Top SQL with Top Events">
            <tr>
                <th class="awrbg" scope="col">SQL ID</th>
                <th class="awrbg" scope="col">FullPlanhash</th>
                <th class="awrbg" scope="col">Planhash</th>
                <th class="awrbg" scope="col">Sampled # of Executions</th>
                <th class="awrbg" scope="col">% Activity</th>
                <th class="awrbg" scope="col">Event</th>
                <th class="awrbg" scope="col">% Event</th>
                <th class="awrbg" scope="col">Top Row Source</th>
                <th class="awrbg" scope="col">% RwSrc</th>
                <th class="awrbg" scope="col">SQL Text</th>
                <th class="awrbg" scope="col">Container Name</th>
            </tr>
            <tr>
                <td align="right" class='awrc'>
                    <a class="awr" href="#22356bkgsdcnh">22356bkgsdcnh</a>
                </td>
                <td align="right" class='awrc'>1024884034</td>
                <td align="right" class='awrc'>585200625</td>
                <td align="right" class='awrc'>2</td>
                <td align="right" class='awrc'>2.60</td>
                <td class='awrc'>CPU + Wait for CPU</td>
                <td align="right" class='awrc'>1.30</td>
                <td class='awrc'>FIXED TABLE - FIXED INDEX</td>
                <td align="right" class='awrc'>1.30</td>
                <td class='awrc'>SELECT COUNT(*) FROM X$KSPPI A...</td>
                <td align="right" class='awrc'>prod</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>
                    <div class="hidden">22356bkgsdcnh</div>
                </td>
                <td align="right" class='awrnc'>
                    <div class="hidden">1024884034</div>
                </td>
                <td align="right" class='awrnc'>
                    <div class="hidden">585200625</div>
                </td>
                <td align="right" class='awrnc'>
                    <div class="hidden">2</div>
                </td>
                <td align="right" class='awrnc'>
                    <div class="hidden">2.5974025974025974025974025974025974026</div>
                </td>
                <td class='awrnc'>resmgr:cpu quantum</td>
                <td align="right" class='awrnc'>1.30</td>
                <td class='awrnc'>FIXED TABLE - FULL</td>
                <td align="right" class='awrnc'>1.30</td>
                <td class='awrnc'></td>
                <td align="right" class='awrnc'>
                    <div class="hidden">prod</div>
                </td>
            </tr>
            <tr>
                <td align="right" class='awrc'>
                    <a class="awr" href="#3mkdy3ns38nxf">3mkdy3ns38nxf</a>
                </td>
                <td align="right" class='awrc'>3637707833</td>
                <td align="right" class='awrc'>1225400184</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" class='awrc'>1.30</td>
                <td class='awrc'>db file sequential read</td>
                <td align="right" class='awrc'>1.30</td>
                <td class='awrc'>DELETE</td>
                <td align="right" class='awrc'>1.30</td>
                <td class='awrc'>** SQL Text Not Available **</td>
                <td align="right" class='awrc'>prod</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>
                    <a class="awr" href="#3vc634zd63yf0">3vc634zd63yf0</a>
                </td>
                <td align="right" class='awrnc'>&#160;</td>
                <td align="right" class='awrnc'>&#160;</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>1.30</td>
                <td class='awrnc'>CPU + Wait for CPU</td>
                <td align="right" class='awrnc'>1.30</td>
                <td class='awrnc'>** Row Source Not Available **</td>
                <td align="right" class='awrnc'>1.30</td>
                <td class='awrnc'>DECLARE job BINARY_INTEGER := ...</td>
                <td align="right" class='awrnc'>prod</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>
                    <a class="awr" href="#3wrrjm9qtr2my">3wrrjm9qtr2my</a>
                </td>
                <td align="right" class='awrc'>&#160;</td>
                <td align="right" class='awrc'>&#160;</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>1.30</td>
                <td class='awrc'>row cache mutex</td>
                <td align="right" class='awrc'>1.30</td>
                <td class='awrc'>** Row Source Not Available **</td>
                <td align="right" class='awrc'>1.30</td>
                <td class='awrc'>SELECT T.CLIENT_ID, T.OPERATIO...</td>
                <td align="right" class='awrc'>prod</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>
                    <a class="awr" href="#4u68w2ms5tnav">4u68w2ms5tnav</a>
                </td>
                <td align="right" class='awrnc'>2657291589</td>
                <td align="right" class='awrnc'>3139749433</td>
                <td align="right" class='awrnc'>1</td>
                <td align="right" class='awrnc'>1.30</td>
                <td class='awrnc'>db file sequential read</td>
                <td align="right" class='awrnc'>1.30</td>
                <td class='awrnc'>** Row Source Not Available **</td>
                <td align="right" class='awrnc'>1.30</td>
                <td class='awrnc'>insert into wri$_adv_sqlt_plan...</td>
                <td align="right" class='awrnc'>prod</td>
            </tr>
        </table>
        <p/>
        <a class="awr" href="#104">Back to Top SQL</a>
        <br/>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <a class="awr" name="10305"></a>
        <h3 class="awr">Top SQL with Top Row Sources</h3>
        <ul></ul>
        <table border="1" summary="Top SQL with Top Row Sources">
            <tr>
                <th class="awrbg" scope="col">SQL ID</th>
                <th class="awrbg" scope="col">FullPlanHash</th>
                <th class="awrbg" scope="col">PlanHash</th>
                <th class="awrbg" scope="col">Sampled # of Executions</th>
                <th class="awrbg" scope="col">% Activity</th>
                <th class="awrbg" scope="col">Row Source</th>
                <th class="awrbg" scope="col">% RwSrc</th>
                <th class="awrbg" scope="col">Top Event</th>
                <th class="awrbg" scope="col">% Event</th>
                <th class="awrbg" scope="col">SQL Text</th>
                <th class="awrbg" scope="col">Container Name</th>
            </tr>
            <tr>
                <td align="right" class='awrc'>
                    <a class="awr" href="#22356bkgsdcnh">22356bkgsdcnh</a>
                </td>
                <td align="right" class='awrc'>1024884034</td>
                <td align="right" class='awrc'>585200625</td>
                <td align="right" class='awrc'>2</td>
                <td align="right" class='awrc'>2.60</td>
                <td class='awrc'>FIXED TABLE - FULL</td>
                <td align="right" class='awrc'>1.30</td>
                <td class='awrc'>resmgr:cpu quantum</td>
                <td align="right" class='awrc'>1.30</td>
                <td class='awrc'>SELECT COUNT(*) FROM X$KSPPI A...</td>
                <td align="right" class='awrc'>prod</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>
                    <div class="hidden">22356bkgsdcnh</div>
                </td>
                <td align="right" class='awrnc'>
                    <div class="hidden">1024884034</div>
                </td>
                <td align="right" class='awrnc'>
                    <div class="hidden">585200625</div>
                </td>
                <td align="right" class='awrnc'>
                    <div class="hidden">2</div>
                </td>
                <td align="right" class='awrnc'>
                    <div class="hidden">2.5974025974025974025974025974025974026</div>
                </td>
                <td class='awrnc'>FIXED TABLE - FIXED INDEX</td>
                <td align="right" class='awrnc'>1.30</td>
                <td class='awrnc'>CPU + Wait for CPU</td>
                <td align="right" class='awrnc'>1.30</td>
                <td class='awrnc'></td>
                <td align="right" class='awrnc'>
                    <div class="hidden">prod</div>
                </td>
            </tr>
            <tr>
                <td align="right" class='awrc'>
                    <a class="awr" href="#3mkdy3ns38nxf">3mkdy3ns38nxf</a>
                </td>
                <td align="right" class='awrc'>3637707833</td>
                <td align="right" class='awrc'>1225400184</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" class='awrc'>1.30</td>
                <td class='awrc'>DELETE</td>
                <td align="right" class='awrc'>1.30</td>
                <td class='awrc'>db file sequential read</td>
                <td align="right" class='awrc'>1.30</td>
                <td class='awrc'>** SQL Text Not Available **</td>
                <td align="right" class='awrc'>prod</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>
                    <a class="awr" href="#3vc634zd63yf0">3vc634zd63yf0</a>
                </td>
                <td align="right" class='awrnc'>&#160;</td>
                <td align="right" class='awrnc'>&#160;</td>
                <td align="right" class='awrnc'>0</td>
                <td align="right" class='awrnc'>1.30</td>
                <td class='awrnc'>** Row Source Not Available **</td>
                <td align="right" class='awrnc'>1.30</td>
                <td class='awrnc'>CPU + Wait for CPU</td>
                <td align="right" class='awrnc'>1.30</td>
                <td class='awrnc'>DECLARE job BINARY_INTEGER := ...</td>
                <td align="right" class='awrnc'>prod</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>
                    <a class="awr" href="#3wrrjm9qtr2my">3wrrjm9qtr2my</a>
                </td>
                <td align="right" class='awrc'>&#160;</td>
                <td align="right" class='awrc'>&#160;</td>
                <td align="right" class='awrc'>0</td>
                <td align="right" class='awrc'>1.30</td>
                <td class='awrc'>** Row Source Not Available **</td>
                <td align="right" class='awrc'>1.30</td>
                <td class='awrc'>row cache mutex</td>
                <td align="right" class='awrc'>1.30</td>
                <td class='awrc'>SELECT T.CLIENT_ID, T.OPERATIO...</td>
                <td align="right" class='awrc'>prod</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>
                    <a class="awr" href="#4u68w2ms5tnav">4u68w2ms5tnav</a>
                </td>
                <td align="right" class='awrnc'>2657291589</td>
                <td align="right" class='awrnc'>3139749433</td>
                <td align="right" class='awrnc'>1</td>
                <td align="right" class='awrnc'>1.30</td>
                <td class='awrnc'>** Row Source Not Available **</td>
                <td align="right" class='awrnc'>1.30</td>
                <td class='awrnc'>db file sequential read</td>
                <td align="right" class='awrnc'>1.30</td>
                <td class='awrnc'>insert into wri$_adv_sqlt_plan...</td>
                <td align="right" class='awrnc'>prod</td>
            </tr>
        </table>
        <p/>
        <a class="awr" href="#104">Back to Top SQL</a>
        <br/>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <a class="awr" name="10370"></a>
        <h3 class="awr">Top SQL using literals</h3>
        <p/>
        No data exists for this section of the report.
<p/>
        <a class="awr" href="#104">Back to Top SQL</a>
        <br/>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <a class="awr" name="10375"></a>
        <h3 class="awr">Top Parsing Module/Action</h3>
        <ul></ul>
        <table border="1" summary="Top Parsing Module/Action">
            <tr>
                <th class="awrbg" scope="col">Module</th>
                <th class="awrbg" scope="col">Action</th>
                <th class="awrbg" scope="col">% Activity</th>
                <th class="awrbg" scope="col">Event</th>
                <th class="awrbg" scope="col">% Event</th>
            </tr>
            <tr>
                <td class='awrc'>sqlplus@localhost.localdomain (TNS V1-V3)</td>
                <td class='awrc'>&#160;</td>
                <td align="right" class='awrc'>1.30</td>
                <td class='awrc'>CPU + Wait for CPU</td>
                <td align="right" class='awrc'>1.30</td>
            </tr>
        </table>
        <p/>
        <a class="awr" href="#104">Back to Top SQL</a>
        <br/>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <a class="awr" name="99997"></a>
        <p/>
        <h3 class="awr">Complete List of SQL Text</h3>
        <p/>
        <table border="1" summary="This table displays the text of the SQL statements which have been
      referred to in the report">
            <tr>
                <th class="awrbg" scope="col">SQL Id</th>
                <th class="awrbg" scope="col">SQL Text</th>
            </tr>
            <tr>
                <td scope="row" class='awrc'>
                    <a class="awr" name="22356bkgsdcnh"></a>
                    22356bkgsdcnh
                </td>
                <td class='awrc'>
                    <pre_sqltext class="awr">SELECT COUNT(*) FROM X$KSPPI A,  X$KSPPCV2 B WHERE A.INDX + 1 = KSPFTCTXPN AND KSPPINM = '_deferred_log_dest_is_valid' AND UPPER(KSPFTCTXVL)='TRUE'</pre_sqltext>
                </td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>
                    <a class="awr" name="3mkdy3ns38nxf"></a>
                    3mkdy3ns38nxf
                </td>
                <td class='awrnc'>
                    <pre_sqltext class="awr">** SQL Text Not Available **</pre_sqltext>
                </td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>
                    <a class="awr" name="3vc634zd63yf0"></a>
                    3vc634zd63yf0
                </td>
                <td class='awrc'>
                    <pre_sqltext class="awr">DECLARE job BINARY_INTEGER := :job;  next_date TIMESTAMP WITH TIME ZONE := :mydate;  broken BOOLEAN := FALSE;  job_name VARCHAR2(128) := :job_name;  job_subname VARCHAR2(128) := :job_subname;  job_owner VARCHAR2(128) := :job_owner;  job_start TIMESTAMP WITH TIME ZONE := :job_start;  job_scheduled_start TIMESTAMP WITH TIME ZONE := :job_scheduled_start;  window_start TIMESTAMP WITH TIME ZONE := :window_start;  window_end TIMESTAMP WITH TIME ZONE := :window_end;  chain_id VARCHAR2(14) :=  :chainid;  credential_owner VARCHAR2(128) := :credown;  credential_name  VARCHAR2(128) := :crednam;  destination_owner VARCHAR2(128) := :destown;  destination_name VARCHAR2(128) := :destnam;  job_dest_id varchar2(14) := :jdestid;  log_id number := :log_id;  BEGIN  declare
                  myinterval number;
                begin
                  myinterval := dbms_pdb.cle
anup_task(5);
                  if myinterval &lt;&gt;0 then
                    next_date := systimestamp +
                      numtodsinterval(myinterval,  'second');
                  end if;
                end;  :mydate := next_date; IF broken THEN :b := 1; ELSE :b := 0; END IF; END; </pre_sqltext>
                </td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>
                    <a class="awr" name="3wrrjm9qtr2my"></a>
                    3wrrjm9qtr2my
                </td>
                <td class='awrnc'>
                    <pre_sqltext class="awr">SELECT T.CLIENT_ID,          T.OPERATION_ID,          T.TARGET_TYPE,          T.TARGET_NAME,          T.CURR_JOB_NAME,          TO_NUMBER(BITAND(T.ATTRIBUTES,  131072)),          CASE NVL((SELECT J.STATE                     FROM DBA_SCHEDULER_JOBS J                    WHERE T.CURR_JOB_NAME = J.JOB_NAME),  'MISSING')           WHEN 'MISSING' THEN 4           WHEN 'RUNNING' THEN 1           WHEN 'DISABLED' THEN 2           WHEN 'SCHEDULED' THEN 3           WHEN 'RETRY SCHEDULED' THEN 99           WHEN 'COMPLETED' THEN 99           WHEN 'BROKEN' THEN 99           WHEN 'FAILED' THEN 99           WHEN 'REMOTE' THEN 99           WHEN 'SUCCEEDED' THEN 99           WHEN 'STOPPED' THEN 99           WHEN 'CHAIN_STALLED' THEN 99           ELSE 99         END AS CONSOLIDATED_STATE,          CASE NVL(JRD.STATUS, 'MISSING')           WHEN 'MISSING' THEN 4           W
HEN 'SUCCEEDED' THEN 10           WHEN 'FAILED' THEN 11           WHEN 'STOPPED' THEN             CASE             WHEN JRD.ADDITIONAL_INFO LIKE '%called by user%' THEN 12             WHEN JRD.ADDITIONAL_INFO LIKE '%window was closed%' THEN 13             WHEN JRD.ADDITIONAL_INFO LIKE 'ORA-01014%' THEN 14               ELSE 15             END           ELSE 99         END AS STATUS,          NVL(JRD.RUN_DURATION,  INTERVAL '0' SECOND),          NVL(JRD.CPU_USED,  INTERVAL '0' SECOND),          NVL(JRD.ERROR#,  0),          NVL(JRD.STATUS, 'NO LOG ENTRY') || '(jrd)' AS DBG_STATUS,          NVL((SELECT J.STATE                FROM DBA_SCHEDULER_JOBS J               WHERE T.CURR_JOB_NAME = J.JOB_NAME), 'MISSING') ||'(jobs)'         AS DBG_STATE,          NVL(JRD.LOG_DATE, TIMESTAMP '2001-01-01 01:01:01.01 +01:01'),          NVL(JRD.LOG_ID,  0)    FROM KET$_CLIENT_TASKS T,  DBA_SCHEDULER_JOB_RUN_DETAILS JRD   WHERE T.CURR_JOB_NAME IS NOT NULL     AND T.CURR_JOB_NAME = JRD.JOB_NAME(+)     AN
D 'SYS' = JRD.OWNER(+)</pre_sqltext>
                </td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>
                    <a class="awr" name="4u68w2ms5tnav"></a>
                    4u68w2ms5tnav
                </td>
                <td class='awrc'>
                    <pre_sqltext class="awr">insert into wri$_adv_sqlt_plans(statement_id,  timestamp,  operation,  options, object_node,  object_owner,  object_name,  object_instance,  object_type, search_columns,  id,  parent_id,  position,  other, optimizer,  cost,  cardinality,  bytes,  other_tag, partition_start,  partition_stop,  partition_id, distribution,  cpu_cost,  io_cost,  temp_space,  access_predicates, filter_predicates,  projection,  time,  qblock_name,  object_alias, plan_id,  depth,  remarks,  other_xml,  outrows,  starts) values(:1, :2, :3, :4, :5, :6, :7, :8, :9, :10, :11, :12, :13, :14, :15, :16, :17, :18, :19, :20, :21, :22, :23, :24, :25, :26, :27, :28, :29, :30, :31, :32, :33, :34, :35, :36, :37, :38)</pre_sqltext>
                </td>
            </tr>
        </table>
        <p/>
        <a class="awr" href="#104">Back to Top SQL</a>
        <br/>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <p/>
        <a class="awr" name="10380"></a>
        <h3 class="awr">Top PL/SQL Procedures</h3>
        <ul>
            <li class="awr">'PL/SQL entry subprogram' represents the application's top-level        entry-point(procedure, function, trigger, package initialization       or RPC call) into PL/SQL. </li>
            <li class="awr">'PL/SQL current subprogram' is the pl/sql subprogram being executed        at the point of sampling . If the value is 'SQL', it represents        the percentage of time spent executing SQL for the particular        plsql entry subprogram</li>
        </ul>
        <table border="1" summary="Top PL/SQL Procedures. . 'PL/SQL entry subprogram' represents the application's top-level entry-point(procedure, function, trigger, package initialization or RPC call) into PL/SQL.. 'PL/SQL current subprogram' is the pl/sql subprogram being executed at the point of sampling . If the value is 'SQL', it represents the percentage of time spent executing SQL for the particular plsql entry subprogram">
            <tr>
                <th class="awrbg" scope="col">PLSQL Entry Subprogram</th>
                <th class="awrbg" scope="col">% Activity</th>
                <th class="awrbg" scope="col">PLSQL Current Subprogram</th>
                <th class="awrbg" scope="col">% Current</th>
                <th class="awrbg" scope="col">Container Name</th>
            </tr>
            <tr>
                <td scope="row" class='awrc'>SYS.DBMS_STATS.GATHER_DATABASE_STATS_JOB_PROC</td>
                <td align="right" class='awrc'>5.19</td>
                <td class='awrc'>SQL</td>
                <td align="right" class='awrc'>5.19</td>
                <td align="right" class='awrc'>prod</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>SYS.DBMS_SPM.EXECUTE_EVOLVE_TASK</td>
                <td align="right" class='awrnc'>2.60</td>
                <td class='awrnc'>SQL</td>
                <td align="right" class='awrnc'>2.60</td>
                <td align="right" class='awrnc'>prod</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>SYS.DBMS_AUTO_REPORT_INTERNAL.I_SAVE_REPORT</td>
                <td align="right" class='awrc'>1.30</td>
                <td class='awrc'>SQL</td>
                <td align="right" class='awrc'>1.30</td>
                <td align="right" class='awrc'>prod</td>
            </tr>
            <tr>
                <td scope="row" class='awrnc'>SYS.DBMS_WORKLOAD_REPOSITORY.ASH_REPORT_HTML</td>
                <td align="right" class='awrnc'>1.30</td>
                <td class='awrnc'>SQL</td>
                <td align="right" class='awrnc'>1.30</td>
                <td align="right" class='awrnc'>prod</td>
            </tr>
            <tr>
                <td scope="row" class='awrc'>SYS.DBMS_QOPATCH.GET_OPATCH_LSINVENTORY</td>
                <td align="right" class='awrc'>1.30</td>
                <td class='awrc'>SQL</td>
                <td align="right" class='awrc'>1.30</td>
                <td align="right" class='awrc'>prod</td>
            </tr>
        </table>
        <p/>
        <br/>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <p/>
        <a class="awr" name="10390"></a>
        <h3 class="awr">Top Java Workload</h3>
        <p/>
        No data exists for this section of the report.
<p/>
        <br/>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <p/>
        <a class="awr" name="10391"></a>
        <h3 class="awr">Top Call Types</h3>
        <ul></ul>
        <table border="1" summary="Top Call Types">
            <tr>
                <th class="awrbg" scope="col">Call Type</th>
                <th class="awrbg" scope="col">Count</th>
                <th class="awrbg" scope="col">% Activity</th>
                <th class="awrbg" scope="col">Avg Active Sessions</th>
            </tr>
            <tr>
                <td scope="row" class='awrc'>LOB/FILE operations</td>
                <td align="right" class='awrc'>8</td>
                <td align="right" class='awrc'>10.39</td>
                <td align="right" class='awrc'>0.00</td>
            </tr>
        </table>
        <p/>
        <br/>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <p/>
        <a class="awr" name="105"></a>
        <h2 class="awr">Top Sessions
</h2>
        <ul>
            <li class="awr">
                <a class="awr" href="#10310">Top Sessions</a>
            </li>
            <li class="awr">
                <a class="awr" href="#10320">Top Blocking Sessions</a>
            </li>
            <li class="awr">
                <a class="awr" href="#10330">Top Sessions running PQs</a>
            </li>
        </ul>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <a class="awr" name="10310"></a>
        <h3 class="awr">Top Sessions</h3>
        <ul>
            <li class="awr">'# Samples Active' shows the number of ASH samples in which the session        was found waiting for that particular event. The percentage shown       in this column is calculated with respect to wall clock time       and not total database activity. </li>
            <li class="awr">'XIDs' shows the number of distinct transaction IDs sampled in ASH        when the session was waiting for that particular event </li>
            <li class="awr">For sessions running Parallel Queries, this section will NOT aggregate        the PQ slave activity into the session issuing the PQ. Refer to        the 'Top Sessions running PQs' section for such statistics.</li>
        </ul>
        <table border="1" summary="Top Sessions. . '# Samples Active' shows the number of ASH samples in which the session was found waiting for that particular event. The percentage shown in this column is calculated with respect to wall clock time and not total database activity.. 'XIDs' shows the number of distinct transaction IDs sampled in ASH when the session was waiting for that particular event. For sessions running Parallel Queries, this section will NOT aggregate the PQ slave activity into the session issuing the PQ. Refer to the 'Top Sessions running PQs' section for such statistics.">
            <tr>
                <th class="awrbg" scope="col">Sid, Serial#</th>
                <th class="awrbg" scope="col">% Activity</th>
                <th class="awrbg" scope="col">Event</th>
                <th class="awrbg" scope="col">% Event</th>
                <th class="awrbg" scope="col">User</th>
                <th class="awrbg" scope="col">Program</th>
                <th class="awrbg" scope="col"># Samples Active</th>
                <th class="awrbg" scope="col">XIDs</th>
            </tr>
            <tr>
                <td align="right" scope="row" class='awrc'>4,63866</td>
                <td align="right" class='awrc'>45.45</td>
                <td class='awrc'>CPU + Wait for CPU</td>
                <td align="right" class='awrc'>45.45</td>
                <td class='awrc'>SYS</td>
                <td class='awrc'>oracle@localho...domain (PSP0)</td>
                <td align="right" class='awrc'>35/4,926 [  1%]</td>
                <td align="right" class='awrc'>0</td>
            </tr>
            <tr>
                <td align="right" scope="row" class='awrnc'>4,54507</td>
                <td align="right" class='awrnc'>20.78</td>
                <td class='awrnc'>CPU + Wait for CPU</td>
                <td align="right" class='awrnc'>20.78</td>
                <td class='awrnc'>SYS</td>
                <td class='awrnc'>oracle@localho...domain (PSP0)</td>
                <td align="right" class='awrnc'>16/4,926 [  0%]</td>
                <td align="right" class='awrnc'>0</td>
            </tr>
            <tr>
                <td align="right" scope="row" class='awrc'>66,42886</td>
                <td align="right" class='awrc'>5.19</td>
                <td class='awrc'>CPU + Wait for CPU</td>
                <td align="right" class='awrc'>3.90</td>
                <td class='awrc'>SYS</td>
                <td class='awrc'>oracle@localho...domain (J000)</td>
                <td align="right" class='awrc'>3/4,926 [  0%]</td>
                <td align="right" class='awrc'>0</td>
            </tr>
            <tr>
                <td align="right" scope="row" class='awrnc'>
                    <div class="hidden">66,42886</div>
                </td>
                <td align="right" class='awrnc'>
                    <div class="hidden">5.19480519480519480519480519480519480519</div>
                </td>
                <td class='awrnc'>db file sequential read</td>
                <td align="right" class='awrnc'>1.30</td>
                <td class='awrnc'>
                    <div class="hidden">SYS</div>
                </td>
                <td class='awrnc'>
                    <div class="hidden">oracle@localho...domain (J000)</div>
                </td>
                <td align="right" class='awrnc'>1/4,926 [  0%]</td>
                <td align="right" class='awrnc'>1</td>
            </tr>
            <tr>
                <td align="right" scope="row" class='awrc'>30,15437</td>
                <td align="right" class='awrc'>3.90</td>
                <td class='awrc'>CPU + Wait for CPU</td>
                <td align="right" class='awrc'>1.30</td>
                <td class='awrc'>SYS</td>
                <td class='awrc'>oracle@localho...domain (MMON)</td>
                <td align="right" class='awrc'>1/4,926 [  0%]</td>
                <td align="right" class='awrc'>0</td>
            </tr>
            <tr>
                <td align="right" scope="row" class='awrnc'>
                    <div class="hidden">30,15437</div>
                </td>
                <td align="right" class='awrnc'>
                    <div class="hidden">3.8961038961038961038961038961038961039</div>
                </td>
                <td class='awrnc'>log file sync</td>
                <td align="right" class='awrnc'>1.30</td>
                <td class='awrnc'>
                    <div class="hidden">SYS</div>
                </td>
                <td class='awrnc'>
                    <div class="hidden">oracle@localho...domain (MMON)</div>
                </td>
                <td align="right" class='awrnc'>1/4,926 [  0%]</td>
                <td align="right" class='awrnc'>0</td>
            </tr>
            <tr>
                <td align="right" scope="row" class='awrc'>
                    <div class="hidden">30,15437</div>
                </td>
                <td align="right" class='awrc'>
                    <div class="hidden">3.8961038961038961038961038961038961039</div>
                </td>
                <td class='awrc'>oracle thread bootstrap</td>
                <td align="right" class='awrc'>1.30</td>
                <td class='awrc'>
                    <div class="hidden">SYS</div>
                </td>
                <td class='awrc'>
                    <div class="hidden">oracle@localho...domain (MMON)</div>
                </td>
                <td align="right" class='awrc'>1/4,926 [  0%]</td>
                <td align="right" class='awrc'>0</td>
            </tr>
            <tr>
                <td align="right" scope="row" class='awrnc'>38,12817</td>
                <td align="right" class='awrnc'>2.60</td>
                <td class='awrnc'>flashback log file write</td>
                <td align="right" class='awrnc'>2.60</td>
                <td class='awrnc'>SYS</td>
                <td class='awrnc'>oracle@localho...domain (RVWR)</td>
                <td align="right" class='awrnc'>2/4,926 [  0%]</td>
                <td align="right" class='awrnc'>0</td>
            </tr>
        </table>
        <p/>
        <a class="awr" href="#105">Back to Top Sessions</a>
        <br/>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <a class="awr" name="10320"></a>
        <h3 class="awr">Top Blocking Sessions</h3>
        <ul>
            <li class="awr">Blocking session activity percentages are calculated with respect to        waits on enqueues, latches and &quot;buffer busy &quot;only  </li>
            <li class="awr">'% Activity' represents the load on the database caused by        a particular blocking session </li>
            <li class="awr">'# Samples Active' shows the number of ASH samples in which the        blocking session was found active. </li>
            <li class="awr">'XIDs' shows the number of distinct transaction IDs sampled in ASH        when the blocking session was found active.</li>
        </ul>
        <table border="1" summary="Top Blocking Sessions. . Blocking session activity percentages are calculated with respect to waits on enqueues, latches and &quot;buffer busy&quot; only . '% Activity' represents the load on the database caused by a particular blocking session. '# Samples Active' shows the number of ASH samples in which the blocking session was found active.. 'XIDs' shows the number of distinct transaction IDs sampled in ASH when the blocking session was found active.">
            <tr>
                <th class="awrbg" scope="col">Blocking Sid (Inst)</th>
                <th class="awrbg" scope="col">% Activity</th>
                <th class="awrbg" scope="col">Event Caused</th>
                <th class="awrbg" scope="col">% Event</th>
                <th class="awrbg" scope="col">User</th>
                <th class="awrbg" scope="col">Program</th>
                <th class="awrbg" scope="col"># Samples Active</th>
                <th class="awrbg" scope="col">XIDs</th>
            </tr>
            <tr>
                <td align="right" scope="row" class='awrc'>19,50536(     1)</td>
                <td align="right" class='awrc'>1.30</td>
                <td class='awrc'>log file sync</td>
                <td align="right" class='awrc'>1.30</td>
                <td class='awrc'>SYS</td>
                <td class='awrc'>oracle@localho...domain (LGWR)</td>
                <td align="right" class='awrc'>1/4,926 [  0%]</td>
                <td align="right" class='awrc'>0</td>
            </tr>
            <tr>
                <td align="right" scope="row" class='awrnc'>30,15437(     1)</td>
                <td align="right" class='awrnc'>1.30</td>
                <td class='awrnc'>enq: PR - contention</td>
                <td align="right" class='awrnc'>1.30</td>
                <td class='awrnc'>SYS</td>
                <td class='awrnc'>oracle@localho...domain (MMON)</td>
                <td align="right" class='awrnc'>3/4,926 [  0%]</td>
                <td align="right" class='awrnc'>0</td>
            </tr>
        </table>
        <p/>
        <a class="awr" href="#105">Back to Top Sessions</a>
        <br/>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <a class="awr" name="10330"></a>
        <h3 class="awr">Top Sessions running PQs</h3>
        <p/>
        No data exists for this section of the report.
<p/>
        <a class="awr" href="#105">Back to Top Sessions</a>
        <br/>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <p/>
        <a class="awr" name="106"></a>
        <h2 class="awr">Top Objects/Files/Latches
</h2>
        <ul>
            <li class="awr">
                <a class="awr" href="#10340">Top DB Objects</a>
            </li>
            <li class="awr">
                <a class="awr" href="#10350">Top DB Files</a>
            </li>
            <li class="awr">
                <a class="awr" href="#10360">Top Latches</a>
            </li>
        </ul>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <a class="awr" name="10340"></a>
        <h3 class="awr">Top DB Objects</h3>
        <ul>
            <li class="awr">With respect to Application, Cluster, User I/O, buffer busy waits and     In-Memory DB events only. </li>
            <li class="awr">Tablespace name is not available for reports generated from the root PDB     of a consolidated database. </li>
            <li class="awr">When ** MISSING ** occurs, some of the object attributes may not be available.</li>
        </ul>
        <table border="1" summary="Top DB Objects. . With respect to Application, Cluster, User I/O, buffer busy waits and In-Memory DB events only.. Tablespace name is not available for reports generated from the root PDB of a consolidated database.. When ** MISSING ** occurs, some of the object attributes may not be available.">
            <tr>
                <th class="awrbg" scope="col">Object ID</th>
                <th class="awrbg" scope="col">% Activity</th>
                <th class="awrbg" scope="col">Event</th>
                <th class="awrbg" scope="col">% Event</th>
                <th class="awrbg" scope="col">Object Name (Type)</th>
                <th class="awrbg" scope="col">Tablespace</th>
                <th class="awrbg" scope="col">Container Name</th>
            </tr>
            <tr>
                <td align="right" scope="row" class='awrc'>74545</td>
                <td align="right" class='awrc'>1.30</td>
                <td class='awrc'>db file sequential read</td>
                <td align="right" class='awrc'>1.30</td>
                <td class='awrc'>SYS.WRH$_SYSSTAT.WRH$_SYSSTAT_626857547_49 (TABLE PARTITION)</td>
                <td class='awrc'>SYSAUX</td>
                <td align="right" class='awrc'>prod</td>
            </tr>
        </table>
        <p/>
        <a class="awr" href="#106">Back to Top Objects/Files/Latches</a>
        <br/>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <a class="awr" name="10350"></a>
        <h3 class="awr">Top DB Files</h3>
        <ul>
            <li class="awr">With respect to Cluster and User I/O events only.</li>
        </ul>
        <table border="1" summary="Top DB Files. . With respect to Cluster and User I/O events only.">
            <tr>
                <th class="awrbg" scope="col">File ID</th>
                <th class="awrbg" scope="col">% Activity</th>
                <th class="awrbg" scope="col">Event</th>
                <th class="awrbg" scope="col">% Event</th>
                <th class="awrbg" scope="col">File Name</th>
                <th class="awrbg" scope="col">Tablespace</th>
            </tr>
            <tr>
                <td align="right" scope="row" class='awrc'>3</td>
                <td align="right" class='awrc'>1.30</td>
                <td class='awrc'>db file sequential read</td>
                <td align="right" class='awrc'>1.30</td>
                <td class='awrc'>/u01/app/oracle/oradata/PROD/sysaux01.dbf</td>
                <td class='awrc'>SYSAUX</td>
            </tr>
        </table>
        <p/>
        <a class="awr" href="#106">Back to Top Objects/Files/Latches</a>
        <br/>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <a class="awr" name="10360"></a>
        <h3 class="awr">Top Latches</h3>
        <p/>
        No data exists for this section of the report.
<p/>
        <a class="awr" href="#106">Back to Top Objects/Files/Latches</a>
        <br/>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <p/>
        <a class="awr" name="10200"></a>
        <h3 class="awr">Activity Over Time</h3>
        <ul>
            <li class="awr">Analysis period is divided into smaller time slots </li>
            <li class="awr">Top 3 events are reported in each of those slots </li>
            <li class="awr">'Slot Count' shows the number of ASH samples in that slot </li>
            <li class="awr">'Event Count' shows the number of ASH samples waiting for    that event in that slot </li>
            <li class="awr">'% Event' is 'Event Count' over all ASH samples in the analysis period</li>
        </ul>
        <table border="1" summary="Activity Over Time. . Analysis period is divided into smaller time slots. Top 3 events are reported in each of those slots. 'Slot Count' shows the number of ASH samples in that slot. 'Event Count' shows the number of ASH samples waiting for that event in that slot. '% Event' is 'Event Count' over all ASH samples in the analysis period">
            <tr>
                <th class="awrbg" scope="col">Slot Time (Duration)</th>
                <th class="awrbg" scope="col">Slot Count</th>
                <th class="awrbg" scope="col">Event</th>
                <th class="awrbg" scope="col">Event Count</th>
                <th class="awrbg" scope="col">% Event</th>
            </tr>
            <tr>
                <td align="right" class='awrc'>11:30:00  (30.0 min)</td>
                <td align="right" class='awrc'>16</td>
                <td class='awrc'>CPU + Wait for CPU</td>
                <td align="right" class='awrc'>15</td>
                <td align="right" class='awrc'>19.48</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>
                    <div class="hidden">11:30:00  (30.0 min)</div>
                </td>
                <td align="right" class='awrnc'>
                    <div class="hidden">16</div>
                </td>
                <td class='awrnc'>db file async I/O submit</td>
                <td align="right" class='awrnc'>1</td>
                <td align="right" class='awrnc'>1.30</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>12:00:00  (80.0 min)</td>
                <td align="right" class='awrc'>22</td>
                <td class='awrc'>CPU + Wait for CPU</td>
                <td align="right" class='awrc'>22</td>
                <td align="right" class='awrc'>28.57</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>21:20:00  (80.0 min)</td>
                <td align="right" class='awrnc'>12</td>
                <td class='awrnc'>CPU + Wait for CPU</td>
                <td align="right" class='awrnc'>7</td>
                <td align="right" class='awrnc'>9.09</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>
                    <div class="hidden">21:20:00  (80.0 min)</div>
                </td>
                <td align="right" class='awrc'>
                    <div class="hidden">12</div>
                </td>
                <td class='awrc'>db file sequential read</td>
                <td align="right" class='awrc'>3</td>
                <td align="right" class='awrc'>3.90</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>
                    <div class="hidden">21:20:00  (80.0 min)</div>
                </td>
                <td align="right" class='awrnc'>
                    <div class="hidden">12</div>
                </td>
                <td class='awrnc'>log file parallel write</td>
                <td align="right" class='awrnc'>1</td>
                <td align="right" class='awrnc'>1.30</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>22:40:00  (80.0 min)</td>
                <td align="right" class='awrc'>10</td>
                <td class='awrc'>CPU + Wait for CPU</td>
                <td align="right" class='awrc'>8</td>
                <td align="right" class='awrc'>10.39</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>
                    <div class="hidden">22:40:00  (80.0 min)</div>
                </td>
                <td align="right" class='awrnc'>
                    <div class="hidden">10</div>
                </td>
                <td class='awrnc'>flashback log file write</td>
                <td align="right" class='awrnc'>1</td>
                <td align="right" class='awrnc'>1.30</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>
                    <div class="hidden">22:40:00  (80.0 min)</div>
                </td>
                <td align="right" class='awrc'>
                    <div class="hidden">10</div>
                </td>
                <td class='awrc'>log file sync</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" class='awrc'>1.30</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>00:00:00  (71.1 min)</td>
                <td align="right" class='awrnc'>17</td>
                <td class='awrnc'>CPU + Wait for CPU</td>
                <td align="right" class='awrnc'>12</td>
                <td align="right" class='awrnc'>15.58</td>
            </tr>
            <tr>
                <td align="right" class='awrc'>
                    <div class="hidden">00:00:00  (71.1 min)</div>
                </td>
                <td align="right" class='awrc'>
                    <div class="hidden">17</div>
                </td>
                <td class='awrc'>db file async I/O submit</td>
                <td align="right" class='awrc'>1</td>
                <td align="right" class='awrc'>1.30</td>
            </tr>
            <tr>
                <td align="right" class='awrnc'>
                    <div class="hidden">00:00:00  (71.1 min)</div>
                </td>
                <td align="right" class='awrnc'>
                    <div class="hidden">17</div>
                </td>
                <td class='awrnc'>enq: PR - contention</td>
                <td align="right" class='awrnc'>1</td>
                <td align="right" class='awrnc'>1.30</td>
            </tr>
        </table>
        <p/>
        <br/>
        <a class="awr" href="#top">Back to Top</a>
        <p/>
        <p/>End of Report

    </body>
</html>

