<html><head></head><body>
<hr>
<h1>Electrical Power System (EPS)</h1>
<h2>Overview</h2>
<p>The <strong>Electrical Power System (EPS)</strong> is the backbone of the space station, responsible for generating, storing, regulating, and distributing power to all onboard subsystems.</p>
<p>This wiki page covers two perspectives:</p>
<ol>
<li>
<p><strong>Real ISS EPS Architecture</strong> – how the system works on the International Space Station.</p>
</li>
<li>
<p><strong>Simulation in Space Station OS</strong> – how these components are modelled in ROS 2 nodes for your EPS demo.</p>
</li>
</ol>
<hr>
<h2>1. Real ISS EPS Architecture</h2>
<p>The ISS EPS works as a <strong>primary–secondary power distribution network</strong>. It ensures that solar energy is efficiently harvested, stored in batteries, and routed to station modules at regulated voltage.</p>
<h3>Power Flow</h3>
<ol>
<li>
<p><strong>Solar Array (PV Module)</strong></p>
<ul>
<li>
<p>Main source of power when the ISS is in sunlight.</p>
</li>
<li>
<p>Output depends on sun angle and <strong>beta angle</strong> (station’s tilt relative to the sun).</p>
</li>
</ul>
</li>
<li>
<p><strong>SSU – Sequential Shunt Unit</strong></p>
<ul>
<li>
<p>Maintains array output voltage between <strong>138–173 V</strong>.</p>
</li>
<li>
<p>Shunts excess current to keep the bus regulated.</p>
</li>
</ul>
</li>
<li>
<p><strong>DCSU – DC Switching Unit</strong></p>
<ul>
<li>
<p>Acts as a switching hub for solar array power.</p>
</li>
<li>
<p>Works with the <strong>BCDU</strong> to charge or discharge batteries.</p>
</li>
</ul>
</li>
<li>
<p><strong>BCDU – Battery Charge/Discharge Unit</strong></p>
<ul>
<li>
<p>Charges batteries during sunlight.</p>
</li>
<li>
<p>Supplies power from batteries during eclipse (when no sunlight).</p>
</li>
<li>
<p>Protects against <strong>overcurrent, overvoltage, and undervoltage</strong>.</p>
</li>
</ul>
</li>
<li>
<p><strong>MBSU – Main Bus Switching Unit</strong></p>
<ul>
<li>
<p>Combines inputs from multiple solar channels.</p>
</li>
<li>
<p>Selects healthy buses and routes them downstream.</p>
</li>
<li>
<p>Outputs <strong>126–173 V</strong> primary power bus.</p>
</li>
</ul>
</li>
<li>
<p><strong>DDCU – DC-to-DC Converter Unit</strong></p>
<ul>
<li>
<p>Converts high-voltage primary bus to <strong>124.5 V ±1.5 V</strong> regulated secondary bus.</p>
</li>
<li>
<p>Ensures stable delivery to station loads.</p>
</li>
</ul>
</li>
<li>
<p><strong>PDU / PDB – Power Distribution Units &amp; Boxes</strong></p>
<ul>
<li>
<p>Deliver power from DDCUs to specific loads (computers, pumps, ECLSS systems, payload racks, etc.).</p>
</li>
</ul>
</li>
</ol>
<hr>
<h3>Sunlight vs. Eclipse Operations</h3>
<ul>
<li>
<p><strong>In Sunlight:</strong><br>
Solar arrays generate power → bus regulated by SSU → DCSU/BCDU direct power + charge batteries → MBSU selects channels → DDCU regulates to 124.5 V → PDUs distribute power.</p>
</li>
<li>
<p><strong>In Eclipse:</strong><br>
Solar arrays inactive → BCDU discharges batteries → MBSU routes battery power → DDCU regulates → PDUs distribute.</p>
</li>
</ul>
<hr>
<h3>ISS EPS Block Diagram</h3>
<p><img src="https://github.com/user-attachments/assets/804fb5b8-a6a4-4db1-9c3a-d8741a5b4dac" alt="ISS EPS Diagram"></p>
<p>Key voltages:</p>
<ul>
<li>
<p><strong>138–173 V</strong> from solar array via SSU.</p>
</li>
<li>
<p><strong>126–173 V</strong> after MBSU routing.</p>
</li>
<li>
<p><strong>124.5 V ±1.5 V</strong> regulated secondary power.</p>
</li>
</ul>
<hr>
<h2>2. EPS in Space Station OS Simulation</h2>
<p>In Space Station OS, the EPS is <strong>abstracted into ROS 2 nodes</strong>. Each node represents one subsystem in the real architecture.</p>
<hr>
<h3><strong>SARJ – Solar Array Tracking</strong></h3>
<ul>
<li>
<p><strong>File:</strong> <code>sarj_mock.cpp</code></p>
</li>
<li>
<p><strong>Role:</strong> Simulates <strong>Solar Alpha Rotary Joint</strong> tracking of the sun.</p>
</li>
<li>
<p><strong>Outputs:</strong></p>
<ul>
<li>
<p>Publishes <code>/solar/voltage</code> (solar array voltage estimate).</p>
</li>
</ul>
</li>
</ul>
<p>Equivalent to: <strong>PV Module + SSU/DCSU behavior.</strong></p>
<hr>
<h3><strong>Battery Manager</strong></h3>
<ul>
<li>
<p><strong>File:</strong> <code>battery_health.cpp</code></p>
</li>
<li>
<p><strong>Role:</strong> Models each <strong>Battery ORU (Orbital Replacement Unit)</strong>.</p>
</li>
<li>
<p><strong>Interfaces:</strong></p>
<ul>
<li>
<p>Publishes <code>/battery/battery_bms_&lt;ID&gt;/health</code> (<code>sensor_msgs/BatteryState</code>).</p>
</li>
<li>
<p>Responds to <code>/charge</code> and <code>/discharge</code> services.</p>
</li>
</ul>
</li>
<li>
<p><strong>Features:</strong></p>
<ul>
<li>
<p>Simulates voltage rise/drop with charge/discharge.</p>
</li>
<li>
<p>Enforces safety rules: prevents &lt;70 V (undervoltage) or &gt;120 V (overcharge).</p>
</li>
</ul>
</li>
</ul>
<p>Equivalent to: <strong>Battery ORUs with BMS protections.</strong></p>
<hr>
<h3><strong>BCDU – Battery Charge/Discharge Unit</strong></h3>
<ul>
<li>
<p><strong>File:</strong> <code>bcdu_device.cpp</code></p>
</li>
<li>
<p><strong>Role:</strong> Coordinates <strong>all battery operations</strong>.</p>
</li>
<li>
<p><strong>Interfaces:</strong></p>
<ul>
<li>
<p>ROS 2 <strong>Action Server</strong> on <code>/bcdu/operation</code>.</p>
</li>
<li>
<p>Subscribes to <code>/solar/voltage</code> and all battery health topics.</p>
</li>
<li>
<p>Publishes <code>/bcdu/status</code> and <code>/eps/diagnostics</code>.</p>
</li>
</ul>
</li>
<li>
<p><strong>Features:</strong></p>
<ul>
<li>
<p>Parallelizes <code>/charge</code> and <code>/discharge</code> service calls to all healthy ORUs.</p>
</li>
<li>
<p>Fault isolation if current &gt;127 A or voltage unsafe.</p>
</li>
<li>
<p>Automatic <strong>safe mode</strong> entry on fault detection.</p>
</li>
</ul>
</li>
</ul>
<p>Equivalent to: <strong>BCDU + DCSU logic.</strong></p>
<hr>
<h3><strong>MBSU – Main Bus Switching Unit</strong></h3>
<ul>
<li>
<p><strong>File:</strong> <code>mbsu_distributor.cpp</code></p>
</li>
<li>
<p><strong>Role:</strong> Selects and routes channel power.</p>
</li>
<li>
<p><strong>Interfaces:</strong></p>
<ul>
<li>
<p>Subscribes to <code>/mbsu/channel_&lt;N&gt;/voltage</code>.</p>
</li>
<li>
<p>Publishes <code>/ddcu/input_voltage</code>.</p>
</li>
</ul>
</li>
<li>
<p><strong>Features:</strong></p>
<ul>
<li>
<p><code>selectHealthyChannels()</code> chooses the top 2 channels with voltage &gt;120 V.</p>
</li>
<li>
<p>Averages their voltage and publishes to <code>/ddcu/input_voltage</code>.</p>
</li>
<li>
<p>Warns via diagnostics if &lt;2 healthy channels.</p>
</li>
</ul>
</li>
</ul>
<p>Equivalent to: <strong>MBSU bus combiner and selector.</strong></p>
<hr>
<h3><strong>DDCU – DC-to-DC Converter Unit</strong> (Planned)</h3>
<ul>
<li>
<p><strong>Future Node</strong></p>
</li>
<li>
<p>Converts <code>/ddcu/input_voltage</code> (126–173 V) → regulated <strong>124.5 V</strong>.</p>
</li>
<li>
<p>Would eventually supply loads like <strong>ECLSS, Thermal, Comms</strong>.</p>
</li>
</ul>
<p>Equivalent to: <strong>DDCU voltage regulator.</strong></p>
<hr>
<h2>3. Diagnostics &amp; Fault Handling</h2>
<ul>
<li>
<p>All EPS nodes publish to <code>/eps/diagnostics</code> (<code>diagnostic_msgs/DiagnosticStatus</code>).</p>
</li>
</ul>
<h3>Fault Conditions</h3>
<ul>
<li>
<p><strong>BCDU:</strong> Overcurrent or out-of-range voltage.</p>
</li>
<li>
<p><strong>Battery Manager:</strong> Overcharge or undervoltage.</p>
</li>
<li>
<p><strong>MBSU:</strong> Insufficient healthy channels.</p>
</li>
</ul>
<p>Diagnostics can be viewed in GUI dashboards or logged for offline analysis.</p>
<hr>
<h2>4. Launch Sequence</h2>
<p>To bring up the EPS simulation:</p>
<pre><code class="language-bash">ros2 run demo_eps sarj_mock
ros2 run demo_eps battery_health
ros2 run demo_eps bcdu_device
ros2 run demo_eps mbsu_distributor
</code></pre>
<hr>
<h2>5. Summary</h2>

Real ISS Component | Simulation Node | File | Function
-- | -- | -- | --
PV Module + SSU/DCSU | SARJ | sarj_mock.cpp | Publishes solar voltage
Battery ORUs | Battery Manager | battery_health.cpp | Battery health + charge/discharge
BCDU + DCSU | BCDU | bcdu_device.cpp | Charge/discharge control, diagnostics
MBSU | MBSU | mbsu_distributor.cpp | Channel selection, bus output
DDCU | (Future) DDCU | planned | Secondary voltage regulation


<hr>
</body></html>