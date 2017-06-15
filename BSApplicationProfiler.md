# Application Profiler ( BSApplicationProfiler )
***

The Application Profiler (BSApplicationProfiler) is the main application that will get the enabled projects from the database and syncs that information to the local SQLite database.  From there it will monitor the system processes to see if any of those processes match the processes listed in the database.  Once a match occurs, it will launch the application monitor ( BSAP_AppMonitor ) for that process to start collecting data.

Switches  BSAP_AppMonitor

<table>
<tr>
<th>switch</yh>
<th>Description</th>
</tr>
<tr>
<td>/name=[process name]</td>
<td>The name of the process</td>
</tr>
<tr>
<td>/pid=[number]</td>
<td>The Process ID that assigned by the system</td>
</tr>
<tr>
<td>/aid=[number]</td>
<td></td>
</tr>
<tr>
<td>/interval=[number]</td>
<td></td>
</tr>
</table>