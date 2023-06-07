```xml
<mamecheat version="1">
  <cheat desc="Simplified EJB Code">
    <script state="run">
      <action>maincpu.mw@006C07E=0A00</action>
    </script>
  </cheat>
  
  <cheat desc="Infinite Time">
    <script state="on">
      <action>temp0 =maincpu.md@0001B8C</action>
    </script>
    <script state="run">
      <action>maincpu.md@0001B8C=0300C0D7</action>
    </script>
    <script state="off">
      <action>maincpu.md@0001B8C=temp0 </action>
    </script>
  </cheat>

  <cheat desc="Infinite Fatality Time">
    <script state="on">
      <action>temp0 =maincpu.mw@00025AA</action>
    </script>
    <script state="run">
      <action>maincpu.mw@00025AA=C0F2</action>
    </script>
    <script state="off">
      <action>maincpu.mw@00025AA=temp0 </action>
    </script>
  </cheat>

  <cheat desc="Hit Anywhere (Both Players)">
    <script state="on">
      <action>temp0 =maincpu.mw@005FF20</action>
    </script>
    <script state="run">
      <action>maincpu.mw@005FF20=C004</action> <!-- This ROM cheat was made by nolberto82 -->
    </script>
    <script state="off">
      <action>maincpu.mw@005FF20=temp0 </action>
    </script>
  </cheat>

  <cheat desc="Select Kombat Code"> <comment>This is for every game mode. It may cause palette corruption if enabled before the battle screen.</comment>
    <parameter>
      <item value="0x00642468">Galaxian</item>
      <item value="0x00044440">UNIKORIV REFERRI-Sans Power (No Power)</item>
      <item value="0x00033000">Half Energy P1</item>
      <item value="0x00707000">Quarter Energy P1</item>
      <item value="0x00000033">Half Energy P2</item>
      <item value="0x00000707">Quarter Energy P2</item>
      <item value="0x00020020">Blocking Disabled</item>
      <item value="0x00100100">Throwing Disabled</item>
      <item value="0x00010010">Throwing Encouraged</item>
      <item value="0x00788322">Fast Uppercut Recovery</item>
      <item value="0x00987123">No Powerbars</item>
      <item value="0x00282282">No Fear</item>
      <item value="0x00466466">Infinite Run</item>
      <item value="0x00688422">Dark Kombat</item>
      <item value="0x00460460">Randper Kombat (Method 1)</item>
      <item value="0x00444444">Randper Kombat (Method 2)</item>
      <item value="0x00985125">Psycho Kombat</item>
      <item value="0x00300300">Silent Kombat</item>
      <item value="0x00227227">Explosive Kombat (Only for 2 on 2 Endurance)</item>
      <item value="0x00022220">Explosive Kombat, Throwing Disabled (Only for 2 on 2 Endurance)</item>
      <item value="0x00033564">Winner Battles Shao Kahn</item>
      <item value="0x00205205">Winner Battles Smoke</item>
      <item value="0x00769342">Winner Battles Noob Saibot</item>
      <item value="0x00969141">Winner Battles Motaro</item>
	  <item value="0x00123926">Message - There's No Knowledge That's Not Power</item>
      <item value="0x00987666">Message - Hold Flippers During Casino Run</item>
      <item value="0x00550550">Message - Go see Mortal Kombat, The Live Tour!</item>
      <item value="0x00004400">Message - Whacha Gun Do ? - E.B.</item>
      <item value="0x00122221">Message - Skunky !! - E.F.</item>
      <item value="0x00999999">Display Version Number</item>
	  <item value="0x00072179">Kritical Kombat</item>
	  <item value="0x00696969">Doge Kombat</item>
	  <item value="0x00061291">Bloody Kolorful Kombat</item>
	  <item value="0x00021483">Bloody Kombat</item>
      <item value="0x00091190">Kombat Zone - Bell Tower</item>
      <item value="0x00933933">Kombat Zone - Blue Portal</item>
	  <item value="0x00004700">Kombat Zone - The Cavern</item>
      <item value="0x00330033">Kombat Zone - Jades Desert</item>
      <item value="0x00050050">Kombat Zone - Noob's Dorfen</item>
      <item value="0x00666444">Kombat Zone - Scorpion's Lair</item>
      <item value="0x00123901">Kombat Zone - Soul Chamber</item>
      <item value="0x00880220">Kombat Zone - The Balcony</item>
      <item value="0x00077022">Kombat Zone - The Bridge</item>
      <item value="0x00666333">Kombat Zone - The Graveyard</item>
      <item value="0x00820028">Kombat Zone - The Pit III</item>
      <item value="0x00343343">Kombat Zone - The Roof</item>
      <item value="0x00079035">Kombat Zone - The Street</item>
      <item value="0x00880088">Kombat Zone - The Subway</item>
      <item value="0x00600040">Kombat Zone - The Temple</item>
      <item value="0x00002003">Kombat Zone - The Waterfront</item>
    </parameter>
    <script state="on">
      <action>temp0 =maincpu.mw@002174</action>
      <action>temp1 =maincpu.md@002176</action>
    </script>
    <script state="run">
      <action>maincpu.mw@002174=09E5</action> <!-- This piece of the code is the write instruction -->
      <action>maincpu.md@002176=param</action> <!-- This is the kombat kode, easy-ified -->
    </script>
    <script state="off">
      <action>maincpu.mw@002174=temp0 </action>
      <action>maincpu.md@002176=temp1 </action>
    </script>
  </cheat>

  <cheat desc="Select Kombat Zone"> <comment>Enable on the Character Select screen [DON'T USE with the 'Select Starting Zone' cheat ]</comment>
    <parameter>
      <item value="0x00">The Subway</item>
      <item value="0x01">The Street</item>
	  <item value="0x02">The Bank</item>
      <item value="0x03">The Roof</item>
      <item value="0x04">The Balcony</item>
      <item value="0x05">The Bridge</item>
      <item value="0x06">Soul Chamber</item>
      <item value="0x07">Bell Tower</item>
      <item value="0x08">The Temple</item>
      <item value="0x09">The Graveyard</item>
      <item value="0x0A">The Pit III</item>
      <item value="0x0B">The Waterfront</item>
      <item value="0x0C">Scorpion's Lair</item>
      <item value="0x0D">Shao Kahn's Throne Room</item>
      <item value="0x0E">Jade's Desert</item>
      <item value="0x0F">Blue Portal</item>
      <item value="0x10">Purple Portal</item>
	  <item value="0x11">(Continue Screen)</item>
	  <item value="0x12">Red Portal</item>
	  <item value="0x13">Test 1</item>
	  <item value="0x14">Test 2</item>
	  <item value="0x15">Test 3</item>
	  <item value="0x16">Test 4</item>
      <item value="0x17">(Red Tunnel)</item>
      <item value="0x18">Noob's Dorfen</item>
	  <item value="0x19">Test 5</item>
	  <item value="0x1A">Test 6</item>
	  <item value="0x1B">Test 7</item>
	  <item value="0x1C">Test 8</item>
	  <item value="0x1D">Test 9</item>
	  <item value="0x1E">Test 10</item>
	  <item value="0x1F">Test 11</item>
    </parameter>
    <script state="change">
      <action>maincpu.pb@1062260=param</action>
    </script>
  </cheat>

  <cheat desc="Always have No Powerbars">
    <parameter>
      <item value="0x00">Enabled</item>
      <item value="0x01">Disabled</item>
    </parameter>
    <script state="run">
      <action>maincpu.pb@1062120=param</action>
    </script>
  </cheat>

  <cheat desc="Always have No Throwing">
    <parameter>
      <item value="0x01">Enabled</item>
      <item value="0x00">Disabled</item>
    </parameter>
    <script state="run">
      <action>maincpu.pb@1062AE0=param</action>
    </script>
  </cheat>

  <cheat desc="Always have No Blocking">
    <parameter>
      <item value="0x01">Enabled</item>
      <item value="0x00">Disabled</item>
    </parameter>
    <script state="run">
      <action>maincpu.pb@1062B00=param</action>
    </script>
  </cheat>

  <cheat desc="Always have Unlimited Run">
    <parameter>
      <item value="0x01">Enabled</item>
      <item value="0x00">Disabled</item>
    </parameter>
    <script state="run">
      <action>maincpu.pb@1062BF0=param</action>
    </script>
  </cheat>

  <cheat desc="Always have Fast Uppercut Recovery">
    <parameter>
      <item value="0x01">Enabled</item>
      <item value="0x00">Disabled</item>
    </parameter>
    <script state="run">
      <action>maincpu.pb@1062BE0=param</action>
    </script>
  </cheat>

  <cheat desc="Select Perm Fatality Type"> <comment>Automatic Stage Fatality (Use in Kombat Zones - The Subway, Bell Tower, The Pit III, Scorpion's Lair)</comment> <!-- This ROM cheat was made by syndromtr -->
    <parameter>
      <item value="0x02">CPU always finishes with a Fatality</item>
      <item value="0x01">Automatic Fatality</item>
      <item value="0x03">Automatic Stage Fatality</item>
    </parameter>
    <script state="on">
      <action>temp0 =maincpu.mw@006BA80</action>
      <action>temp1 =maincpu.mb@00653B3</action>
      <action>temp2 =maincpu.mw@00653C0</action>
      <action>temp3 =maincpu.mw@0065524</action>
    </script>
    <script state="run">
      <action>maincpu.mw@006BA80=temp0 </action>
      <action>maincpu.mb@00653B3=temp1 </action>
      <action>maincpu.mw@00653C0=temp2 </action>
      <action>maincpu.mw@0065524=temp3 </action>
      <action condition="param==01 OR param==03">maincpu.mw@006BA80=09E4</action>
      <action condition="param==01 OR param==02">maincpu.mb@00653B3=C0</action>
      <action condition="param==01 OR param==03">maincpu.mw@00653C0=0300</action>
      <action condition="param==01 OR param==02">maincpu.mw@0065524=0300</action>
    </script>
    <script state="off">
      <action>maincpu.mw@006BA80=temp0 </action>
      <action>maincpu.mb@00653B3=temp1 </action>
      <action>maincpu.mw@00653C0=temp2 </action>
      <action>maincpu.mw@0065524=temp3 </action>
    </script>
  </cheat>

  <cheat desc="Enable Single Opponent Endurance Matches"> <comment>Round ends after defeating the first instead of all CPU opponents during an endurance match.</comment>
    <script state="run">
      <action>maincpu.mw@0001398=C00B</action> <!-- Tower Endurance --> <!-- This ROM cheat was made by Abystus -->
      <action>maincpu.mw@000184C=C00B</action> <!-- Mega Endurance -->
    </script>
    <script state="off">
      <action>maincpu.mw@0001398=C90B, maincpu.mw@000184C=C90B</action>
    </script>
  </cheat>

  <cheat desc="Stage Modifier">
    <parameter>
      <item value="0x00">Subway</item>
      <item value="0x01">The Street</item>
      <item value="0x02">#The Bank (Removed in UMK3. Uses Jade's Desert background. Uses Bank music.)</item>
      <item value="0x03">Rooftop</item>
      <item value="0x04">The Balcony</item>
      <item value="0x05">The Bridge</item>
      <item value="0x06">Soul Chamber</item>
      <item value="0x07">Bell Tower</item>
      <item value="0x08">The Temple</item>
      <item value="0x09">Graveyard</item>
      <item value="0x0A">The Pit 3</item>
      <item value="0x0B">Waterfront</item>
      <item value="0x0C">Scorpion's Lair</item>
      <item value="0x0D">The Cave</item>
      <item value="0x0E">Jade's Desert</item>
      <item value="0x0F">Continue Screen</item>
      <item value="0x10">Blue Portal</item>
      <item value="0x11">Continue Screen</item>
      <item value="0x12">#Red Portal (Removed in UMK3. Uses Jade's Desert background.)</item>
      <item value="0x13">Choose Your Destiny Screen (Blue Portal. Background only. Fighters above background.)</item>
      <item value="0x14">Versus/Longest Winning Streak Screen (Background only. Fighters above background.)</item>
      <item value="0x15">Game Mode Screen (Background only. Fighters above background.)</item>
      <item value="0x16">Game Mode Screen (Background only. Fighters above background.)</item>
      <item value="0x17">MK3 Choose Your Destiny Screen (Red Portal. Background only.)</item>
      <item value="0x18">Noob's Dorfen</item>
    </parameter>
    <script state="run">
      <action>maincpu.pb@01062260=param</action>
    </script>
  </cheat>

  <cheat desc="Human Smoke Transformation Character Modifier"> <comment>Works for both players. Will announce character as Smoke. Will show Smoke's name in life bar during transformation round.</comment>
    <parameter>
      <item value="0x5600">Kano</item>
      <item value="0x1820">Sonya</item>
      <item value="0x1840">Jax</item>
      <item value="0x1860">Nightwolf</item>
      <item value="0x1880">Sub-Zero</item>
      <item value="0x18A0">Stryker</item>
      <item value="0x18C0">Sindel</item>
      <item value="0x18E0">Sector</item>
      <item value="0x1900">Cyrax</item>
      <item value="0x1920">Kung Lao</item>
      <item value="0x1940">Kabal</item>
      <item value="0x1960">Sheeva</item>
      <item value="0x1980">Shang Tsung</item>
      <item value="0x19A0">Liu Kang</item>
      <item value="0x19C0">Robo-Smoke</item>
      <item value="0x19E0">Kitana</item>
      <item value="0x1A00">Jade</item>
      <item value="0x1A20">Mileena</item>
      <item value="0x1A40">Scorpion</item>
      <item value="0x1A60">Reptile</item>
      <item value="0x1A80">Ermac</item>
      <item value="0x1AA0">Classic Sub-Zero</item>
      <item value="0x1AC0">Human Smoke</item>
      <item value="0x1AE0">Noob Saibot</item>
      <item value="0x1B00">#Motaro</item>
      <item value="0x1B20">#Shao Kahn</item>
	  <item value="0x1B40">#Rain</item>
	  <item value="0x1B60">#Chameleon</item>
	  <item value="0x1B80">#Triborg</item>
	  <item value="0x1BA0">#Khameleon</item>
	  <item value="0x1BC0">#Unknown01</item>
	  <item value="0x1BE0">#Unknown02</item>
    </parameter>
    <script state="run">
      <action>maincpu.mw@0004F36=param</action> <!-- This ROM cheat was made by Abystus -->
    </script>
    <script state="off">
      <action>maincpu.mw@0004F36=1AC0</action>
    </script>
  </cheat>

  <cheat desc="Finish Him/Her After Every Round"> <comment>Doesn't work against hidden characters or bosses.</comment>
    <script state="run">
      <action>maincpu.mw@00013D2=0300</action> <!-- This ROM cheat was made by Abystus -->
    </script>
    <script state="off">
      <action>maincpu.mw@00013D2=CB16</action>
    </script>
  </cheat>

  <cheat desc="Player Takes All Damage">
    <parameter>
      <item value="0x00">Player 1</item>
      <item value="0x01">Player 2</item>
    </parameter>
    <script state="run">
      <action>maincpu.mw@005FF4E=C001, maincpu.mw@006003A=C009</action> <!-- Player 1 --> <!-- This ROM cheat was made by Abystus -->
      <action condition="(param==0x01)">maincpu.mw@005FF4E=0300, maincpu.mw@006003A=0300</action> <!-- Player 2 -->
    </script>
    <script state="off">
      <action>maincpu.mw@005FF4E=CA01, maincpu.mw@006003A=CA09</action>
    </script>
  </cheat>

  <cheat desc="Shang Tsung Easy Morph into"> <comment>Press Block 3 times for morph into selected character.</comment>
    <parameter>
      <item value="0x5729">Kano</item>
      <item value="0x1829">Sonya</item>
      <item value="0x1849">Jax</item>
      <item value="0x1869">Nightwolf</item>
      <item value="0x1889">Sub-Zero</item>
      <item value="0x18A9">Stryker</item>
      <item value="0x18C9">Sindel</item>
      <item value="0x18E9">Sektor</item>
      <item value="0x1909">Cyrax</item>
      <item value="0x1929">Kung Lao</item>
      <item value="0x1949">Kabal</item>
      <item value="0x1969">Sheeva</item>
      <item value="0x19A9">Liu Kang</item>
      <item value="0x19C9">Smoke</item>
      <item value="0x19E9">Kitana</item>
      <item value="0x1A09">Jade</item>
      <item value="0x1A29">#Mileena</item>
      <item value="0x1A49">Scorpion</item>
      <item value="0x1A69">Reptile</item>
      <item value="0x1A89">#Ermac</item>
      <item value="0x1AA9">#Classic Sub-Zero</item>
	  <item value="0x1AC9">#Human Smoke</item>
      <item value="0x1AE9">#Noob Saibot</item>
      <item value="0x1B09">##Motaro</item>
      <item value="0x1B29">##Shao Kahn</item>
	  <item value="0x1B49">#Rain</item>
	  <item value="0x1B69">#Chameleon</item>
	  <item value="0x1B89">#Triborg</item>
	  <item value="0x1BA9">#Khameleon</item>
	  <item value="0x1BC6">#Unknown01</item>
	  <item value="0x1BE9">#Unknown02</item>
    </parameter>
    <script state="on">
      <action>temp0=maincpu.mw@003B182</action>
    </script>
    <script state="run">
      <action>maincpu.mw@003B182=param</action> <!-- This ROM cheat was made by syndromtr -->
    </script>
    <script state="off">
      <action>maincpu.mw@003B182=temp0</action>
    </script>
  </cheat>

  <cheat desc="Select Alternate Outfit"> <comment>This cheat replaces default outfits with alternate ones, for all players. But during most fatalities, the default outfit will appear.</comment>
    <script state="on">
      <action>temp0=maincpu.mw@004D6B0</action>
      <action>temp1=maincpu.mw@0060420</action>
      <action>temp2=maincpu.mw@0060886</action>
      <action>temp3=maincpu.mw@00609EE</action>
      <action>temp4=maincpu.mw@00603B6</action>
      <action>temp5=maincpu.mw@004D6B8</action>
      <action>temp6=maincpu.mw@006044C</action>
      <action>temp7=maincpu.mw@006089C</action>
      <action>temp8=maincpu.mw@0060A04</action>
    </script>
    <script state="run">
      <action>maincpu.mw@004D6B0=4C20</action> <!-- This ROM cheat was made by syndromtr -->
      <action>maincpu.mw@0060420=4C20</action>
      <action>maincpu.mw@0060886=4C20</action>
      <action>maincpu.mw@00609EE=4C20</action>
      <action>maincpu.mw@00603B6=4C20</action>
      <action>maincpu.mw@004D6B8=48E0</action>
      <action>maincpu.mw@006044C=48E0</action>
      <action>maincpu.mw@006089C=48E0</action>
      <action>maincpu.mw@0060A04=48E0</action>
    </script>
    <script state="off">
      <action>maincpu.mw@004D6B0=temp0</action>
      <action>maincpu.mw@0060420=temp1</action>
      <action>maincpu.mw@0060886=temp2</action>
      <action>maincpu.mw@00609EE=temp3</action>
      <action>maincpu.mw@00603B6=temp4</action>
      <action>maincpu.mw@004D6B8=temp5</action>
      <action>maincpu.mw@006044C=temp6</action>
      <action>maincpu.mw@006089C=temp7</action>
      <action>maincpu.mw@0060A04=temp8</action>
    </script>
  </cheat>

  <cheat desc="Enable Khameleon">
	<script state="on">
      <action>temp0 =maincpu.mw@F50E6</action>
    </script>
    <script state="run">
      <action>maincpu.mw@F50E6=FFE0</action>
    </script>
    <script state="off">
      <action>maincpu.mw@F50E6=temp0 </action>
    </script>
  </cheat>

  <cheat desc=" "/>

  <cheat desc="P1 Infinite Energy">
    <script state="run">
      <action>maincpu.pb@1060A60=A6</action>
    </script>
  </cheat>

  <cheat desc="P1 Drain all Energy Now!"> <comment>(Use AFTER fight start!)</comment>
    <script state="on">
      <action>maincpu.pb@1060A60=00</action>
    </script>
  </cheat>

  <cheat desc="P1 Infinite Turbo">
    <script state="run">
      <action>maincpu.pb@1060A70=30</action>
    </script>
  </cheat>

  <cheat desc="P1 Select Character">
    <parameter>
      <item value="0x00">Kano</item>
      <item value="0x01">Sonya</item>
      <item value="0x02">Jax</item>
      <item value="0x03">Nightwolf</item>
      <item value="0x04">Sub-Zero</item>
      <item value="0x05">Stryker</item>
      <item value="0x06">Sindel</item>
      <item value="0x07">Sektor</item>
      <item value="0x08">Cyrax</item>
      <item value="0x09">Kung Lao</item>
      <item value="0x0A">Kabal</item>
      <item value="0x0B">Sheeva</item>
      <item value="0x0C">Shang Tsung</item>
      <item value="0x0D">Liu Kang</item>
      <item value="0x0E">Smoke</item>
      <item value="0x0F">Kitana</item>
      <item value="0x10">Jade</item>
      <item value="0x11">#Mileena</item>
      <item value="0x12">Scorpion</item>
      <item value="0x13">Reptile</item>
      <item value="0x14">#Ermac</item>
      <item value="0x15">#Classic Sub-Zero</item>
      <item value="0x16">#Human Smoke</item>
      <item value="0x17">#Noob Saibot</item>
      <item value="0x18">##Motaro</item> <!-- crash -->
      <item value="0x19">##Shao Kahn</item> <!-- crash -->
	  <item value="0x1A">#Rain</item>
	  <item value="0x1B">#Chameleon</item>
	  <item value="0x1C">#Triborg</item>
	  <item value="0x1D">#Khameleon</item>
	  <item value="0x1E">#Unknown01</item>
	  <item value="0x1F">#Unknown02</item>
    </parameter>
    <script state="run">
      <action condition="maincpu.pb@0101CBF0!=0F AND maincpu.pb@0101CBF0!=0C">maincpu.pb@01060A30=param</action>
    </script>
  </cheat>

  <cheat desc="P1 Select Body Move Set">
    <parameter>
      <item value="0x00">Kano</item>
      <item value="0x01">Sonya</item>
      <item value="0x02">Jax</item>
      <item value="0x03">Nightwolf</item>
      <item value="0x04">Sub-Zero</item>
      <item value="0x05">Stryker</item>
      <item value="0x06">Sindel</item>
      <item value="0x07">Sektor</item>
      <item value="0x08">Cyrax</item>
      <item value="0x09">Kung Lao</item>
      <item value="0x0A">Kabal</item>
      <item value="0x0B">Sheeva</item>
      <item value="0x0C">Shang Tsung</item>
      <item value="0x0D">Liu Kang</item>
      <item value="0x0E">Smoke</item>
      <item value="0x0F">Kitana</item>
      <item value="0x10">Jade</item>
      <item value="0x11">#Mileena#</item>
      <item value="0x12">Scorpion</item>
      <item value="0x13">Reptile</item>
      <item value="0x14">#Ermac#</item>
      <item value="0x15">#Classic Sub-Zero#</item>
      <item value="0x16">Human Smoke</item>
      <item value="0x17">Noob Saibot</item>
      <item value="0x18">Motaro</item>
      <item value="0x19">Shao Kahn</item>
	  <item value="0x1A">#Rain</item>
	  <item value="0x1B">#Chameleon</item>
	  <item value="0x1C">#Triborg</item>
	  <item value="0x1D">#Khameleon</item>
	  <item value="0x1E">#Unknown01</item>
	  <item value="0x1F">#Unknown02</item>
    </parameter>
    <script state="run">
      <action>maincpu.pb@01030640=param</action>
      <action>maincpu.pb@0102F7D0=param</action>
      <action>maincpu.pb@01031AE0=param</action>
      <action>maincpu.pb@0102FBF0=param</action>
      <action>maincpu.pb@01038E60=param</action>
      <action>maincpu.pb@010335B0=param</action>
      <action>maincpu.pb@01030C70=param</action>
      <action>maincpu.pb@010318D0=param</action>
      <action>maincpu.pb@01036940=param</action>
      <action>maincpu.pb@01033BE0=param</action>
      <action>maincpu.pb@010398B0=param</action>
      <action>maincpu.pb@01036F70=param</action>
      <action>maincpu.pb@010316C0=param</action>
      <action>maincpu.pb@01030220=param</action>
      <action>maincpu.pb@0102F1A0=param</action>
      <action>maincpu.pb@0102E330=param</action>
    </script>
  </cheat>

  <cheat desc=" "/>

  <cheat desc="P2 Infinite Energy">
    <script state="run">
      <action>maincpu.pb@1061610=A6</action>
    </script>
  </cheat>

  <cheat desc="P2 Drain all Energy Now!"> <comment>(Use AFTER fight start!)</comment>
    <script state="on">
      <action>maincpu.pb@1061610=00</action>
    </script>
  </cheat>

  <cheat desc="P2 Infinite Turbo">
    <script state="run">
      <action>maincpu.pb@1061620=30</action>
    </script>
  </cheat>

  <cheat desc="P2 Select Character">
    <parameter>
      <item value="0x00">Kano</item>
      <item value="0x01">Sonya</item>
      <item value="0x02">Jax</item>
      <item value="0x03">Nightwolf</item>
      <item value="0x04">Sub-Zero</item>
      <item value="0x05">Stryker</item>
      <item value="0x06">Sindel</item>
      <item value="0x07">Sektor</item>
      <item value="0x08">Cyrax</item>
      <item value="0x09">Kung Lao</item>
      <item value="0x0A">Kabal</item>
      <item value="0x0B">Sheeva</item>
      <item value="0x0C">Shang Tsung</item>
      <item value="0x0D">Liu Kang</item>
      <item value="0x0E">Smoke</item>
      <item value="0x0F">Kitana</item>
      <item value="0x10">Jade</item>
      <item value="0x11">#Mileena</item>
      <item value="0x12">Scorpion</item>
      <item value="0x13">Reptile</item>
      <item value="0x14">#Ermac</item>
      <item value="0x15">#Classic Sub-Zero</item>
      <item value="0x16">#Human Smoke</item>
      <item value="0x17">#Noob Saibot</item>
      <item value="0x18">##Motaro</item>
      <item value="0x19">##Shao Kahn</item>
	  <item value="0x1A">#Rain</item>
	  <item value="0x1B">#Chameleon</item>
	  <item value="0x1C">#Triborg</item>
	  <item value="0x1D">#Khameleon</item>
	  <item value="0x1E">#Unknown01</item>
	  <item value="0x1F">#Unknown02</item>
    </parameter>
    <script state="run">
      <action condition="maincpu.pb@0101CBF0!=0F AND maincpu.pb@0101CBF0!=0C">maincpu.pb@010615E0=param</action>
    </script>
  </cheat>

  <cheat desc="P2 Select Body Move Set">
    <parameter>
      <item value="0x00">Kano</item>
      <item value="0x01">Sonya</item>
      <item value="0x02">Jax</item>
      <item value="0x03">Nightwolf</item>
      <item value="0x04">Sub-Zero</item>
      <item value="0x05">Stryker</item>
      <item value="0x06">Sindel</item>
      <item value="0x07">Sektor</item>
      <item value="0x08">Cyrax</item>
      <item value="0x09">Kung Lao</item>
      <item value="0x0A">Kabal</item>
      <item value="0x0B">Sheeva</item>
      <item value="0x0C">Shang Tsung</item>
      <item value="0x0D">Liu Kang</item>
      <item value="0x0E">Smoke</item>
      <item value="0x0F">Kitana</item>
      <item value="0x10">Jade</item>
      <item value="0x11">#Mileena#</item>
      <item value="0x12">Scorpion</item>
      <item value="0x13">Reptile</item>
      <item value="0x14">#Ermac#</item>
      <item value="0x15">#Classic Sub-Zero#</item>
      <item value="0x16">Human Smoke</item>
      <item value="0x17">Noob Saibot</item>
      <item value="0x18">Motaro</item>
      <item value="0x19">Shao Kahn</item>
	  <item value="0x1A">#Rain</item>
	  <item value="0x1B">#Chameleon</item>
	  <item value="0x1C">#Triborg</item>
	  <item value="0x1D">#Khameleon</item>
	  <item value="0x1E">#Unknown01</item>
	  <item value="0x1F">#Unknown02</item>
    </parameter>
    <script state="run">
      <action>maincpu.pb@01030850=param</action>
      <action>maincpu.pb@0102F9E0=param</action>
      <action>maincpu.pb@01031CF0=param</action>
      <action>maincpu.pb@0102FE00=param</action>
      <action>maincpu.pb@01039070=param</action>
      <action>maincpu.pb@010337C0=param</action>
      <action>maincpu.pb@01030E80=param</action>
      <action>maincpu.pb@01036730=param</action>
      <action>maincpu.pb@010339D0=param</action>
      <action>maincpu.pb@010396A0=param</action>
      <action>maincpu.pb@01036D60=param</action>
      <action>maincpu.pb@010314B0=param</action>
      <action>maincpu.pb@01030010=param</action>
      <action>maincpu.pb@0102EF90=param</action>
      <action>maincpu.pb@0102E120=param</action>
      <action>maincpu.pb@0102F3B0=param</action>
    </script>
  </cheat>

  <cheat desc=" "/>

  <cheat desc="Stop Game reset with pack fatality in subway"> <comment>This causes the game to not crash when Scorpion's Pack Fatality is performed on the Subway stage</comment>
    <script state="run">
      <action>maincpu.mw@002BE18=DE90, maincpu.mw@002BE48=DEF0, maincpu.mw@002BEBC=DEF0, maincpu.mw@002BECE=DEF0</action> <!-- This ROM cheat was made by tehdrewsus -->
      <action>maincpu.mw@002BF1E=DE90, maincpu.mw@002C086=DEF0, maincpu.mw@002C0B8=DEF0, maincpu.mw@002C0BE=DE90</action>
      <action>maincpu.mw@002C0E2=DEF0, maincpu.mw@002C0F2=DE90, maincpu.mw@002CCD2=C080, maincpu.mw@002CCD4=1200</action>
      <action>maincpu.mw@002CCD6=FFE0, maincpu.mw@00C0240=0781, maincpu.mw@00C0242=DBD0, maincpu.mw@00C0244=0105</action>
      <action>maincpu.mw@00C0246=0781, maincpu.mw@00C0248=DE90, maincpu.mw@00C024A=0105, maincpu.mw@00C024C=0781</action>
      <action>maincpu.mw@00C024E=DEF0, maincpu.mw@00C0250=0105, maincpu.mw@00C0252=C080, maincpu.mw@00C0254=66C0</action>
      <action>maincpu.mw@00C0256=FF96</action>
    </script>
    <script state="off">
      <action>maincpu.mw@002BE18=DB90, maincpu.mw@002BE48=DBF0, maincpu.mw@002BEBC=DBF0, maincpu.mw@002BECE=DBF0</action>
      <action>maincpu.mw@002BF1E=DB90, maincpu.mw@002C086=DBF0, maincpu.mw@002C0B8=DBF0, maincpu.mw@002C0BE=DB90</action>
      <action>maincpu.mw@002C0E2=DBF0, maincpu.mw@002C0F2=DB90, maincpu.mw@002CCD2=0781, maincpu.mw@002CCD4=DBD0</action>
      <action>maincpu.mw@002CCD6=0105, maincpu.mw@00C0240=FFFF, maincpu.mw@00C0242=FFFF, maincpu.mw@00C0244=FFFF</action>
      <action>maincpu.mw@00C0246=FFFF, maincpu.mw@00C0248=FFFF, maincpu.mw@00C024A=FFFF, maincpu.mw@00C024C=FFFF</action>
      <action>maincpu.mw@00C024E=FFFF, maincpu.mw@00C0250=FFFF, maincpu.mw@00C0252=FFFF, maincpu.mw@00C0254=FFFF</action>
      <action>maincpu.mw@00C0256=FFFF</action>
    </script>
  </cheat>

  <cheat desc=" "/>
  <cheat desc="If a character isn't enabled, lose a game, and let the"/>
  <cheat desc="continue timer run out. 10 to 30 boxes will appear. Use"/>
  <cheat desc="'Enable (Character)' and let the 9 second timer run out"/>
  <cheat desc="to enable the character. Repeat to unlock next one."/>
  <cheat desc=" "/>

  <cheat desc="Enable Chameleon">
    <script state="on">
      <action>maincpu.pb@1031EE0=07</action>
      <action>maincpu.pb@10320F0=08</action>
      <action>maincpu.pb@1032300=07</action>
      <action>maincpu.pb@1032510=03</action>
      <action>maincpu.pb@1032720=07</action>
      <action>maincpu.pb@1032930=08</action>
      <action>maincpu.pb@1032B40=07</action>
      <action>maincpu.pb@1032D50=04</action>
      <action>maincpu.pb@1032F60=06</action>
      <action>maincpu.pb@1033170=05</action>
      <action>maincpu.pb@1033590=07</action>
      <action>maincpu.pb@10337A0=08</action>
      <action>maincpu.pb@10339B0=07</action>
      <action>maincpu.pb@1033BC0=03</action>
      <action>maincpu.pb@1033DD0=07</action>
      <action>maincpu.pb@1033FE0=08</action>
      <action>maincpu.pb@10341F0=07</action>
      <action>maincpu.pb@1034400=04</action>
      <action>maincpu.pb@1034610=06</action>
      <action>maincpu.pb@1034820=05</action>
      <action>maincpu.pb@1034C40=07</action>
      <action>maincpu.pb@1034E50=08</action>
      <action>maincpu.pb@1035060=07</action>
      <action>maincpu.pb@1035270=03</action>
      <action>maincpu.pb@1035480=07</action>
      <action>maincpu.pb@1035690=08</action>
      <action>maincpu.pb@10358A0=07</action>
      <action>maincpu.pb@1035AB0=04</action>
      <action>maincpu.pb@1035CC0=06</action>
      <action>maincpu.pb@1035ED0=05</action>
    </script>
  </cheat>
  
  <cheat desc="Enable Super Sub Zero">
    <script state="on">
      <action>maincpu.pb@1031EE0=05</action>
      <action>maincpu.pb@10320F0=03</action>
      <action>maincpu.pb@1032300=05</action>
      <action>maincpu.pb@1032510=05</action>
      <action>maincpu.pb@1032720=05</action>
      <action>maincpu.pb@1032930=00</action>
      <action>maincpu.pb@1032B40=04</action>
      <action>maincpu.pb@1032D50=05</action>
      <action>maincpu.pb@1032F60=05</action>
      <action>maincpu.pb@1033170=02</action>
      <action>maincpu.pb@1033590=05</action>
      <action>maincpu.pb@10337A0=03</action>
      <action>maincpu.pb@10339B0=05</action>
      <action>maincpu.pb@1033BC0=05</action>
      <action>maincpu.pb@1033DD0=05</action>
      <action>maincpu.pb@1033FE0=00</action>
      <action>maincpu.pb@10341F0=04</action>
      <action>maincpu.pb@1034400=05</action>
      <action>maincpu.pb@1034610=05</action>
      <action>maincpu.pb@1034820=02</action>
      <action>maincpu.pb@1034C40=05</action>
      <action>maincpu.pb@1034E50=03</action>
      <action>maincpu.pb@1035060=05</action>
      <action>maincpu.pb@1035270=05</action>
      <action>maincpu.pb@1035480=05</action>
      <action>maincpu.pb@1035690=00</action>
      <action>maincpu.pb@10358A0=04</action>
      <action>maincpu.pb@1035AB0=05</action>
      <action>maincpu.pb@1035CC0=05</action>
      <action>maincpu.pb@1035ED0=02</action>
    </script>
  </cheat>

  <cheat desc="Enable Triborg">
    <script state="on">
      <action>maincpu.pb@1031EE0=08</action>
      <action>maincpu.pb@10320F0=02</action>
      <action>maincpu.pb@1032300=07</action>
      <action>maincpu.pb@1032510=09</action>
      <action>maincpu.pb@1032720=06</action>
      <action>maincpu.pb@1032930=06</action>
      <action>maincpu.pb@1032B40=07</action>
      <action>maincpu.pb@1032D50=09</action>
      <action>maincpu.pb@1032F60=08</action>
      <action>maincpu.pb@1033170=04</action>
      <action>maincpu.pb@1033590=08</action>
      <action>maincpu.pb@10337A0=02</action>
      <action>maincpu.pb@10339B0=07</action>
      <action>maincpu.pb@1033BC0=09</action>
      <action>maincpu.pb@1033DD0=06</action>
      <action>maincpu.pb@1033FE0=06</action>
      <action>maincpu.pb@10341F0=07</action>
      <action>maincpu.pb@1034400=09</action>
      <action>maincpu.pb@1034610=08</action>
      <action>maincpu.pb@1034820=04</action>
      <action>maincpu.pb@1034C40=08</action>
      <action>maincpu.pb@1034E50=02</action>
      <action>maincpu.pb@1035060=07</action>
      <action>maincpu.pb@1035270=09</action>
      <action>maincpu.pb@1035480=06</action>
      <action>maincpu.pb@1035690=06</action>
      <action>maincpu.pb@10358A0=07</action>
      <action>maincpu.pb@1035AB0=09</action>
      <action>maincpu.pb@1035CC0=08</action>
      <action>maincpu.pb@1035ED0=04</action>
    </script>
  </cheat>

  <cheat desc="Always Play Galaxian before a 2 player Match">
    <script state="run">
      <action>maincpu.pb@10622E0=64</action>
    </script>
  </cheat>

  <cheat desc="Always Get Scorpion's Lair Krispy! Easter Egg"> <comment>Requires a stage fatality on Scorpion's Lair stage.</comment>
    <script state="run">
      <action>maincpu.mw@005C734=0300</action> <!-- This ROM cheat was made by Abystus -->
      <action>maincpu.mw@005C75C=0300</action>
    </script>
    <script state="off">
      <action>maincpu.mw@005C734=CB0A</action>
      <action>maincpu.mw@005C75C=CB0C</action>
    </script>
  </cheat>

  <cheat desc="Enable Finishers During Round"> <comment>Some finishers may crash the game upon completion, or cause other game breaking issues. Do not use with "Infinite Time" cheat, or the round will never end.</comment>
    <script state="run">
      <action>maincpu.mw@003E34A=1864</action> <!-- This ROM cheat was made by Abystus -->
      <action>maincpu.mw@003E34C=0300</action>
      <action>maincpu.mw@003E34E=0300</action>
      <action>maincpu.mw@003B074=0300</action>
      <action>maincpu.mw@003B094=0300</action>
    </script>
    <script state="off">
      <action>maincpu.mw@003E34A=05A4</action>
      <action>maincpu.mw@003E34C=22A0</action>
      <action>maincpu.mw@003E34E=0106</action>
      <action>maincpu.mw@003B074=CB34</action>
      <action>maincpu.mw@003B094=CB24</action>
    </script>
  </cheat>

  <cheat desc="Repeatable Finishers"> <comment>Allows most finishers and special moves to be interrupted. Will most likely crash the game if you go too crazy with multiple finishers.</comment>
    <script state="run">
      <action>maincpu.mw@003B07C=0300</action> <!-- This ROM cheat was made by Abystus -->
      <action>maincpu.mw@003B0B8=0300</action>
      <action>maincpu.mw@003B094=0300</action>
    </script>
    <script state="off">
      <action>maincpu.mw@003B07C=CB30</action>
      <action>maincpu.mw@003B0B8=CB12</action>
      <action>maincpu.mw@003B094=CB24</action>
    </script>
  </cheat>

  <cheat desc="Kitana Profile Modifier"> <comment>Activate before profile is shown.</comment>
    <parameter>
      <item value="0x5600">Kano (Unused in UMK3.)</item>
      <item value="0x1820">Sonya (Unused in UMK3.)</item>
      <item value="0x1840">Jax (Unused in UMK3.)</item>
      <item value="0x1860">Nightwolf (Unused in UMK3.)</item>
      <item value="0x1880">Sub-Zero (Unused in UMK3.)</item>
      <item value="0x18A0">Stryker (Unused in UMK3.)</item>
      <item value="0x18C0">Sindel (Unused in UMK3.)</item>
      <item value="0x18E0">Sector (Unused in UMK3.)</item>
      <item value="0x1900">Cyrax (Unused in UMK3.)</item>
      <item value="0x1920">Kung Lao (Unused in UMK3.)</item>
      <item value="0x1940">Kabal (Unused in UMK3.)</item>
      <item value="0x1960">Sheeva (Unused in UMK3.)</item>
      <item value="0x1980">Shang Tsung (Unused in UMK3.)</item>
      <item value="0x19A0">Liu Kang (Unused in UMK3.)</item>
      <item value="0x19C0">Robo-Smoke (Unused in UMK3. Uses Lui Kang's text.)</item>
      <item value="0x19E0">Kitana</item>
      <item value="0x1A00">Jade</item>
      <item value="0x1A20">Mileena (Unused in UMK3. Uses Kitana's text.)</item>
      <item value="0x1A40">Scorpion</item>
      <item value="0x1A60">Reptile</item>
      <item value="0x1A80">Ermac (Unused in UMK3. Uses Kitana's text.)</item>
      <item value="0x1AA0">Classic Sub-Zero (Unused in UMK3. Uses Kitana's text.)</item>
      <item value="0x1AC0">Human Smoke (Unused in UMK3. Uses Kitana's text.)</item>
      <item value="0x1AE0">Noob Saibot (Unused in UMK3. Uses Kitana's text.)</item>
      <item value="0x1B00">Motaro (Unused. No profile picture or text.  Announced as "Sonya Wins")</item>
      <item value="0x1B20">Shao Kahn (Unused. No profile picture or text.  Announced as "Jax Wins")</item>
    </parameter>
    <script state="run">
      <action>maincpu.mw@0037B7C=param</action> <!-- This ROM cheat was made by Abystus -->
    </script>
    <script state="off">
      <action>maincpu.mw@0037B7C=19E0</action>
    </script>
  </cheat>

  <cheat desc="Jade Profile Modifier"> <comment>Activate before profile is shown.</comment>
    <parameter>
      <item value="0x5600">Kano (Unused in UMK3.)</item>
      <item value="0x1820">Sonya (Unused in UMK3.)</item>
      <item value="0x1840">Jax (Unused in UMK3.)</item>
      <item value="0x1860">Nightwolf (Unused in UMK3.)</item>
      <item value="0x1880">Sub-Zero (Unused in UMK3.)</item>
      <item value="0x18A0">Stryker (Unused in UMK3.)</item>
      <item value="0x18C0">Sindel (Unused in UMK3.)</item>
      <item value="0x18E0">Sector (Unused in UMK3.)</item>
      <item value="0x1900">Cyrax (Unused in UMK3.)</item>
      <item value="0x1920">Kung Lao (Unused in UMK3.)</item>
      <item value="0x1940">Kabal (Unused in UMK3.)</item>
      <item value="0x1960">Sheeva (Unused in UMK3.)</item>
      <item value="0x1980">Shang Tsung (Unused in UMK3.)</item>
      <item value="0x19A0">Liu Kang (Unused in UMK3.)</item>
      <item value="0x19C0">Robo-Smoke (Unused in UMK3. Uses Lui Kang's text.)</item>
      <item value="0x19E0">Kitana</item>
      <item value="0x1A00">Jade</item>
      <item value="0x1A20">Mileena (Unused in UMK3. Uses Kitana's text.)</item>
      <item value="0x1A40">Scorpion</item>
      <item value="0x1A60">Reptile</item>
      <item value="0x1A80">Ermac (Unused in UMK3. Uses Kitana's text.)</item>
      <item value="0x1AA0">Classic Sub-Zero (Unused in UMK3. Uses Kitana's text.)</item>
      <item value="0x1AC0">Human Smoke (Unused in UMK3. Uses Kitana's text.)</item>
      <item value="0x1AE0">Noob Saibot (Unused in UMK3. Uses Kitana's text.)</item>
      <item value="0x1B00">Motaro (Unused. No profile picture or text.  Announced as "Sonya Wins")</item>
      <item value="0x1B20">Shao Kahn (Unused. No profile picture or text.  Announced as "Jax Wins")</item>
    </parameter>
    <script state="run">
      <action>maincpu.mw@0037B8C=param</action> <!-- This ROM cheat was made by Abystus -->
    </script>
    <script state="off">
      <action>maincpu.mw@0037B8C=1A00</action>
    </script>
  </cheat>

  <cheat desc="Reptile Profile Modifier"> <comment>Activate before profile is shown.</comment>
    <parameter>
      <item value="0x5600">Kano (Unused in UMK3.)</item>
      <item value="0x1820">Sonya (Unused in UMK3.)</item>
      <item value="0x1840">Jax (Unused in UMK3.)</item>
      <item value="0x1860">Nightwolf (Unused in UMK3.)</item>
      <item value="0x1880">Sub-Zero (Unused in UMK3.)</item>
      <item value="0x18A0">Stryker (Unused in UMK3.)</item>
      <item value="0x18C0">Sindel (Unused in UMK3.)</item>
      <item value="0x18E0">Sector (Unused in UMK3.)</item>
      <item value="0x1900">Cyrax (Unused in UMK3.)</item>
      <item value="0x1920">Kung Lao (Unused in UMK3.)</item>
      <item value="0x1940">Kabal (Unused in UMK3.)</item>
      <item value="0x1960">Sheeva (Unused in UMK3.)</item>
      <item value="0x1980">Shang Tsung (Unused in UMK3.)</item>
      <item value="0x19A0">Liu Kang (Unused in UMK3.)</item>
      <item value="0x19C0">Robo-Smoke (Unused in UMK3. Uses Lui Kang's text.)</item>
      <item value="0x19E0">Kitana</item>
      <item value="0x1A00">Jade</item>
      <item value="0x1A20">Mileena (Unused in UMK3. Uses Kitana's text.)</item>
      <item value="0x1A40">Scorpion</item>
      <item value="0x1A60">Reptile</item>
      <item value="0x1A80">Ermac (Unused in UMK3. Uses Kitana's text.)</item>
      <item value="0x1AA0">Classic Sub-Zero (Unused in UMK3. Uses Kitana's text.)</item>
      <item value="0x1AC0">Human Smoke (Unused in UMK3. Uses Kitana's text.)</item>
      <item value="0x1AE0">Noob Saibot (Unused in UMK3. Uses Kitana's text.)</item>
      <item value="0x1B00">Motaro (Unused. No profile picture or text.  Announced as "Sonya Wins")</item>
      <item value="0x1B20">Shao Kahn (Unused. No profile picture or text.  Announced as "Jax Wins")</item>
    </parameter>
    <script state="run">
      <action>maincpu.mw@0037BB8=param</action> <!-- This ROM cheat was made by Abystus -->
    </script>
    <script state="off">
      <action>maincpu.mw@0037BB8=1A60</action>
    </script>
  </cheat>

  <cheat desc="Scorpion Profile Modifier"> <comment>Activate before profile is shown.</comment>
    <parameter>
      <item value="0x5600">Kano (Unused in UMK3.)</item>
      <item value="0x1820">Sonya (Unused in UMK3.)</item>
      <item value="0x1840">Jax (Unused in UMK3.)</item>
      <item value="0x1860">Nightwolf (Unused in UMK3.)</item>
      <item value="0x1880">Sub-Zero (Unused in UMK3.)</item>
      <item value="0x18A0">Stryker (Unused in UMK3.)</item>
      <item value="0x18C0">Sindel (Unused in UMK3.)</item>
      <item value="0x18E0">Sector (Unused in UMK3.)</item>
      <item value="0x1900">Cyrax (Unused in UMK3.)</item>
      <item value="0x1920">Kung Lao (Unused in UMK3.)</item>
      <item value="0x1940">Kabal (Unused in UMK3.)</item>
      <item value="0x1960">Sheeva (Unused in UMK3.)</item>
      <item value="0x1980">Shang Tsung (Unused in UMK3.)</item>
      <item value="0x19A0">Liu Kang (Unused in UMK3.)</item>
      <item value="0x19C0">Robo-Smoke (Unused in UMK3. Uses Lui Kang's text.)</item>
      <item value="0x19E0">Kitana</item>
      <item value="0x1A00">Jade</item>
      <item value="0x1A20">Mileena (Unused in UMK3. Uses Kitana's text.)</item>
      <item value="0x1A40">Scorpion</item>
      <item value="0x1A60">Reptile</item>
      <item value="0x1A80">Ermac (Unused in UMK3. Uses Kitana's text.)</item>
      <item value="0x1AA0">Classic Sub-Zero (Unused in UMK3. Uses Kitana's text.)</item>
      <item value="0x1AC0">Human Smoke (Unused in UMK3. Uses Kitana's text.)</item>
      <item value="0x1AE0">Noob Saibot (Unused in UMK3. Uses Kitana's text.)</item>
      <item value="0x1B00">Motaro (Unused. No profile picture or text.  Announced as "Sonya Wins")</item>
      <item value="0x1B20">Shao Kahn (Unused. No profile picture or text.  Announced as "Jax Wins")</item>
    </parameter>
    <script state="run">
      <action>maincpu.mw@0037BC8=param</action> <!-- This ROM cheat was made by Abystus -->
    </script>
    <script state="off">
      <action>maincpu.mw@0037BC8=1A40</action>
    </script>
  </cheat>

  <cheat desc="Kitana Easier Finishing Moves">
    <script state="on">
      <action>temp0 =maincpu.mw@003BEB8</action>
      <action>temp1 =maincpu.mw@003BE5A</action>
      <action>temp2 =maincpu.mw@003BF12</action>
      <action>temp3 =maincpu.mw@003BE84</action>
      <action>temp4 =maincpu.mw@003BE86</action>
      <action>temp5 =maincpu.mw@003BDA2</action>
      <action>temp6 =maincpu.mw@003BEE2</action>
    </script>
    <script state="run">
      <action>maincpu.mw@003BEB8=0000</action> <!-- This ROM cheat was made by nolberto82 -->
      <action>maincpu.mw@003BE5A=0000</action>
      <action>maincpu.mw@003BF12=0000</action>
      <action>maincpu.mw@003BE84=0007</action>
      <action>maincpu.mw@003BE86=0000</action>
      <action>maincpu.mw@003BDA2=0000</action>
      <action>maincpu.mw@003BEE2=0000</action>
    </script>
    <script state="off">
      <action>maincpu.mw@003BEB8=temp0</action>
      <action>maincpu.mw@003BE5A=temp1</action>
      <action>maincpu.mw@003BF12=temp2</action>
      <action>maincpu.mw@003BE84=temp3</action>
      <action>maincpu.mw@003BE86=temp4</action>
      <action>maincpu.mw@003BDA2=temp5</action>
      <action>maincpu.mw@003BEE2=temp6</action>
    </script>
  </cheat>

  <cheat desc="Reptile Easier Finishing Moves">
    <script state="on">
      <action>temp0 =maincpu.mw@003B7EE</action>
      <action>temp1 =maincpu.mw@003B876</action>
      <action>temp2 =maincpu.mw@003B8A2</action>
      <action>temp3 =maincpu.mw@003B956</action>
      <action>temp4 =maincpu.mw@003B8CE</action>
      <action>temp5 =maincpu.mw@003B81C</action>
    </script>
    <script state="run">
      <action>maincpu.mw@003B7EE=0000</action> <!-- This ROM cheat was made by nolberto82 -->
      <action>maincpu.mw@003B876=0000</action>
      <action>maincpu.mw@003B8A2=0000</action>
      <action>maincpu.mw@003B956=0000</action>
      <action>maincpu.mw@003B8CE=0000</action>
      <action>maincpu.mw@003B81C=0000</action>
    </script>
    <script state="off">
      <action>maincpu.mw@003B7EE=temp0</action>
      <action>maincpu.mw@003B876=temp1</action>
      <action>maincpu.mw@003B8A2=temp2</action>
      <action>maincpu.mw@003B956=temp3</action>
      <action>maincpu.mw@003B8CE=temp4</action>
      <action>maincpu.mw@003B81C=temp5</action>
    </script>
  </cheat>

  <cheat desc="Sonya Easier Finishing Moves">
    <script state="on">
      <action>temp0 =maincpu.mw@003CE20</action>
      <action>temp1 =maincpu.mw@003CE7C</action>
      <action>temp2 =maincpu.mw@003CEAC</action>
      <action>temp3 =maincpu.mw@003CEDC</action>
      <action>temp4 =maincpu.mw@003CE50</action>
      <action>temp5 =maincpu.mw@003CDF0</action>
    </script>
    <script state="run">
      <action>maincpu.mw@003CE20=0000</action> <!-- This ROM cheat was made by nolberto82 -->
      <action>maincpu.mw@003CE7C=0000</action>
      <action>maincpu.mw@003CEAC=0000</action>
      <action>maincpu.mw@003CEDC=0000</action>
      <action>maincpu.mw@003CE50=0000</action>
      <action>maincpu.mw@003CDF0=0000</action>
    </script>
    <script state="off">
      <action>maincpu.mw@003CE20=temp0</action>
      <action>maincpu.mw@003CE7C=temp1</action>
      <action>maincpu.mw@003CEAC=temp2</action>
      <action>maincpu.mw@003CEDC=temp3</action>
      <action>maincpu.mw@003CE50=temp4</action>
      <action>maincpu.mw@003CDF0=temp5</action>
    </script>
  </cheat>

  <cheat desc="Jax Easier Finishing Moves">
    <script state="on">
      <action>temp0 =maincpu.mw@003D094</action>
      <action>temp1 =maincpu.mw@003D00C</action>
      <action>temp2 =maincpu.mw@003D00E</action>
      <action>temp3 =maincpu.mw@003D0C4</action>
      <action>temp4 =maincpu.mw@003D038</action>
      <action>temp5 =maincpu.mw@003D066</action>
      <action>temp6 =maincpu.mw@003CFDC</action>
    </script>
    <script state="run">
      <action>maincpu.mw@003D094=0000</action> <!-- This ROM cheat was made by nolberto82 -->
      <action>maincpu.mw@003D00C=0002</action>
      <action>maincpu.mw@003D00E=0000</action>
      <action>maincpu.mw@003D0C4=0000</action>
      <action>maincpu.mw@003D038=0000</action>
      <action>maincpu.mw@003D066=0000</action>
      <action>maincpu.mw@003CFDC=0000</action>
    </script>
    <script state="off">
      <action>maincpu.mw@003D094=temp0</action>
      <action>maincpu.mw@003D00C=temp1</action>
      <action>maincpu.mw@003D00E=temp2</action>
      <action>maincpu.mw@003D0C4=temp3</action>
      <action>maincpu.mw@003D038=temp4</action>
      <action>maincpu.mw@003D066=temp5</action>
      <action>maincpu.mw@003CFDC=temp6</action>
    </script>
  </cheat>

  <cheat desc="Nightwolf Easier Finishing Moves">
    <script state="on">
      <action>temp0 =maincpu.mw@003CCA8</action>
      <action>temp1 =maincpu.mw@003CD34</action>
      <action>temp2 =maincpu.mw@003CCDA</action>
      <action>temp3 =maincpu.mw@003CC4C</action>
      <action>temp4 =maincpu.mw@003CD04</action>
      <action>temp5 =maincpu.mw@003CC7E</action>
    </script>
    <script state="run">
      <action>maincpu.mw@003CCA8=0000</action> <!-- This ROM cheat was made by nolberto82 -->
      <action>maincpu.mw@003CD34=0000</action>
      <action>maincpu.mw@003CCDA=0000</action>
      <action>maincpu.mw@003CC4C=0000</action>
      <action>maincpu.mw@003CD04=0000</action>
      <action>maincpu.mw@003CC7E=0000</action>
    </script>
    <script state="off">
      <action>maincpu.mw@003CCA8=temp0</action>
      <action>maincpu.mw@003CD34=temp1</action>
      <action>maincpu.mw@003CCDA=temp2</action>
      <action>maincpu.mw@003CC4C=temp3</action>
      <action>maincpu.mw@003CD04=temp4</action>
      <action>maincpu.mw@003CC7E=temp5</action>
    </script>
  </cheat>

  <cheat desc="Jade Easier Finishing Moves">
    <script state="on">
      <action>temp0 =maincpu.mw@003BB52</action>
      <action>temp1 =maincpu.mw@003BC0C</action>
      <action>temp2 =maincpu.mw@003BC92</action>
      <action>temp3 =maincpu.mw@003BD46</action>
      <action>temp4 =maincpu.mw@003BD1A</action>
      <action>temp5 =maincpu.mw@003BC36</action>
    </script>
    <script state="run">
      <action>maincpu.mw@003BB52=0000</action> <!-- This ROM cheat was made by nolberto82 -->
      <action>maincpu.mw@003BC0C=0000</action>
      <action>maincpu.mw@003BC92=0000</action>
      <action>maincpu.mw@003BD46=0000</action>
      <action>maincpu.mw@003BD1A=0000</action>
      <action>maincpu.mw@003BC36=0000</action>
    </script>
    <script state="off">
      <action>maincpu.mw@003BB52=temp0</action>
      <action>maincpu.mw@003BC0C=temp1</action>
      <action>maincpu.mw@003BC92=temp2</action>
      <action>maincpu.mw@003BD46=temp3</action>
      <action>maincpu.mw@003BD1A=temp4</action>
      <action>maincpu.mw@003BC36=temp5</action>
    </script>
  </cheat>

  <cheat desc="Scorpion Easier Finishing Moves">
    <script state="on">
      <action>temp0 =maincpu.mw@003B5F6</action>
      <action>temp1 =maincpu.mw@003B682</action>
      <action>temp2 =maincpu.mw@003B620</action>
      <action>temp3 =maincpu.mw@003B622</action>
      <action>temp4 =maincpu.mw@003B53A</action>
      <action>temp5 =maincpu.mw@003B652</action>
      <action>temp6 =maincpu.mw@003B596</action>
    </script>
    <script state="run">
      <action>maincpu.mw@003B5F6=0000</action> <!-- This ROM cheat was made by nolberto82 -->
      <action>maincpu.mw@003B682=0000</action>
      <action>maincpu.mw@003B620=0009</action>
      <action>maincpu.mw@003B622=0000</action>
      <action>maincpu.mw@003B53A=0000</action>
      <action>maincpu.mw@003B652=0000</action>
      <action>maincpu.mw@003B596=0000</action>
    </script>
    <script state="off">
      <action>maincpu.mw@003B5F6=temp0</action>
      <action>maincpu.mw@003B682=temp1</action>
      <action>maincpu.mw@003B620=temp2</action>
      <action>maincpu.mw@003B622=temp3</action>
      <action>maincpu.mw@003B53A=temp4</action>
      <action>maincpu.mw@003B652=temp5</action>
      <action>maincpu.mw@003B596=temp6</action>
    </script>
  </cheat>

  <cheat desc="Kano Easier Finishing Moves">
    <script state="on">
      <action>temp0 =maincpu.mw@003C3FA</action>
      <action>temp1 =maincpu.mw@003DF4E</action>
      <action>temp2 =maincpu.mw@003C482</action>
      <action>temp3 =maincpu.mw@003C42A</action>
      <action>temp4 =maincpu.mw@003DF7A</action>
      <action>temp5 =maincpu.mw@003C456</action>
    </script>
    <script state="run">
      <action>maincpu.mw@003C3FA=0000</action> <!-- This ROM cheat was made by nolberto82 -->
      <action>maincpu.mw@003DF4E=0000</action>
      <action>maincpu.mw@003C482=0000</action>
      <action>maincpu.mw@003C42A=0000</action>
      <action>maincpu.mw@003DF7A=0000</action>
      <action>maincpu.mw@003C456=0000</action>
    </script>
    <script state="off">
      <action>maincpu.mw@003C3FA=temp0</action>
      <action>maincpu.mw@003DF4E=temp1</action>
      <action>maincpu.mw@003C482=temp2</action>
      <action>maincpu.mw@003C42A=temp3</action>
      <action>maincpu.mw@003DF7A=temp4</action>
      <action>maincpu.mw@003C456=temp5</action>
    </script>
  </cheat>

  <cheat desc="Mileena Easier Finishing Moves">
    <script state="on">
      <action>temp0 =maincpu.mw@003BA6A</action>
      <action>temp1 =maincpu.mw@003B9E2</action>
      <action>temp2 =maincpu.mw@003BAC6</action>
      <action>temp3 =maincpu.mw@003B9B2</action>
      <action>temp4 =maincpu.mw@003B984</action>
      <action>temp5 =maincpu.mw@003B986</action>
      <action>temp6 =maincpu.mw@003BA0E</action>
    </script>
    <script state="run">
      <action>maincpu.mw@003BA6A=0000</action> <!-- This ROM cheat was made by nolberto82 -->
      <action>maincpu.mw@003B9E2=0000</action>
      <action>maincpu.mw@003BAC6=0000</action>
      <action>maincpu.mw@003B9B2=0000</action>
      <action>maincpu.mw@003B984=0008</action>
      <action>maincpu.mw@003B986=0000</action>
      <action>maincpu.mw@003BA0E=0000</action>
    </script>
    <script state="off">
      <action>maincpu.mw@003BA6A=temp0</action>
      <action>maincpu.mw@003B9E2=temp1</action>
      <action>maincpu.mw@003BAC6=temp2</action>
      <action>maincpu.mw@003B9B2=temp3</action>
      <action>maincpu.mw@003B984=temp4</action>
      <action>maincpu.mw@003B986=temp5</action>
      <action>maincpu.mw@003BA0E=temp6</action>
    </script>
  </cheat>

  <cheat desc="Ermac Easier Finishing Moves">
    <script state="on">
      <action>temp0 =maincpu.mw@003A4EE</action>
      <action>temp1 =maincpu.mw@003A54C</action>
      <action>temp2 =maincpu.mw@003A57C</action>
    </script>
    <script state="run">
      <action>maincpu.mw@003A4EE=0000</action> <!-- This ROM cheat was made by nolberto82 -->
      <action>maincpu.mw@003A54C=0000</action>
      <action>maincpu.mw@003A57C=0000</action>
    </script>
    <script state="off">
      <action>maincpu.mw@003A4EE=temp0</action>
      <action>maincpu.mw@003A54C=temp1</action>
      <action>maincpu.mw@003A57C=temp2</action>
    </script>
  </cheat>

  <cheat desc="Classic Sub Zero Easier Finishing Moves">
    <script state="on">
      <action>temp0 =maincpu.mw@003C870</action>
      <action>temp1 =maincpu.mw@003C89A</action>
      <action>temp2 =maincpu.mw@003C89C</action>
    </script>
    <script state="run">
      <action>maincpu.mw@003C870=0000</action> <!-- This ROM cheat was made by nolberto82 -->
      <action>maincpu.mw@003C89A=0007</action>
      <action>maincpu.mw@003C89C=0000</action>
    </script>
    <script state="off">
      <action>maincpu.mw@003C870=temp0</action>
      <action>maincpu.mw@003C89A=temp1</action>
      <action>maincpu.mw@003C89C=temp2</action>
    </script>
  </cheat>

  <cheat desc="Sub Zero Easier Finishing Moves">
    <script state="on">
      <action>temp0 =maincpu.mw@003C9B4</action>
      <action>temp1 =maincpu.mw@003C9E2</action>
      <action>temp2 =maincpu.mw@003CA12</action>
      <action>temp3 =maincpu.mw@003CBC0</action>
      <action>temp4 =maincpu.mw@003CA3C</action>
      <action>temp5 =maincpu.mw@003CB94</action>
    </script>
    <script state="run">
      <action>maincpu.mw@003C9B4=0000</action> <!-- This ROM cheat was made by nolberto82 -->
      <action>maincpu.mw@003C9E2=0000</action>
      <action>maincpu.mw@003CA12=0000</action>
      <action>maincpu.mw@003CBC0=0000</action>
      <action>maincpu.mw@003CA3C=0000</action>
      <action>maincpu.mw@003CB94=0000</action>
    </script>
    <script state="off">
      <action>maincpu.mw@003C9B4=temp0</action>
      <action>maincpu.mw@003C9E2=temp1</action>
      <action>maincpu.mw@003CA12=temp2</action>
      <action>maincpu.mw@003CBC0=temp3</action>
      <action>maincpu.mw@003CA3C=temp4</action>
      <action>maincpu.mw@003CB94=temp5</action>
    </script>
  </cheat>

  <cheat desc="Sektor Easier Finishing Moves">
    <script state="on">
      <action>temp0 =maincpu.mw@003C5D0</action>
      <action>temp1 =maincpu.mw@003C5A2</action>
      <action>temp2 =maincpu.mw@003C544</action>
      <action>temp3 =maincpu.mw@003C572</action>
      <action>temp4 =maincpu.mw@003C4E6</action>
      <action>temp5 =maincpu.mw@003C512</action>
    </script>
    <script state="run">
      <action>maincpu.mw@003C5D0=0000</action> <!-- This ROM cheat was made by nolberto82 -->
      <action>maincpu.mw@003C5A2=0000</action>
      <action>maincpu.mw@003C544=0000</action>
      <action>maincpu.mw@003C572=0000</action>
      <action>maincpu.mw@003C4E6=0000</action>
      <action>maincpu.mw@003C512=0000</action>
    </script>
    <script state="off">
      <action>maincpu.mw@003C5D0=temp0</action>
      <action>maincpu.mw@003C5A2=temp1</action>
      <action>maincpu.mw@003C544=temp2</action>
      <action>maincpu.mw@003C572=temp3</action>
      <action>maincpu.mw@003C4E6=temp4</action>
      <action>maincpu.mw@003C512=temp5</action>
    </script>
  </cheat>

  <cheat desc="Sindel Easier Finishing Moves">
    <script state="on">
      <action>temp0 =maincpu.mw@003C7BA</action>
      <action>temp1 =maincpu.mw@003C7E4</action>
      <action>temp2 =maincpu.mw@003C76A</action>
      <action>temp3 =maincpu.mw@003C70E</action>
      <action>temp4 =maincpu.mw@003C6E6</action>
      <action>temp5 =maincpu.mw@003C840</action>
    </script>
    <script state="run">
      <action>maincpu.mw@003C7BA=0000</action> <!-- This ROM cheat was made by nolberto82 -->
      <action>maincpu.mw@003C7E4=0000</action>
      <action>maincpu.mw@003C76A=0000</action>
      <action>maincpu.mw@003C70E=0000</action>
      <action>maincpu.mw@003C6E6=0000</action>
      <action>maincpu.mw@003C840=0000</action>
    </script>
    <script state="off">
      <action>maincpu.mw@003C7BA=temp0</action>
      <action>maincpu.mw@003C7E4=temp1</action>
      <action>maincpu.mw@003C76A=temp2</action>
      <action>maincpu.mw@003C70E=temp3</action>
      <action>maincpu.mw@003C6E6=temp4</action>
      <action>maincpu.mw@003C840=temp5</action>
    </script>
  </cheat>

  <cheat desc="Stryker Easier Finishing Moves">
    <script state="on">
      <action>temp0 =maincpu.mw@003D0F4</action>
      <action>temp1 =maincpu.mw@003D150</action>
      <action>temp2 =maincpu.mw@003D122</action>
      <action>temp3 =maincpu.mw@003D2BE</action>
      <action>temp4 =maincpu.mw@003D264</action>
      <action>temp5 =maincpu.mw@003D1DA</action>
    </script>
    <script state="run">
      <action>maincpu.mw@003D0F4=0000</action> <!-- This ROM cheat was made by nolberto82 -->
      <action>maincpu.mw@003D150=0000</action>
      <action>maincpu.mw@003D122=0000</action>
      <action>maincpu.mw@003D2BE=0000</action>
      <action>maincpu.mw@003D264=0000</action>
      <action>maincpu.mw@003D1DA=0000</action>
    </script>
    <script state="off">
      <action>maincpu.mw@003D0F4=temp0</action>
      <action>maincpu.mw@003D150=temp1</action>
      <action>maincpu.mw@003D122=temp2</action>
      <action>maincpu.mw@003D2BE=temp3</action>
      <action>maincpu.mw@003D264=temp4</action>
      <action>maincpu.mw@003D1DA=temp5</action>
    </script>
  </cheat>

  <cheat desc="Cyrax Easier Finishing Moves">
    <script state="on">
      <action>temp0 =maincpu.mw@003C5FC</action>
      <action>temp1 =maincpu.mw@003C5FE</action>
      <action>temp2 =maincpu.mw@003C6B6</action>
      <action>temp3 =maincpu.mw@003C65C</action>
      <action>temp4 =maincpu.mw@003C62A</action>
      <action>temp5 =maincpu.mw@003C4B6</action>
      <action>temp6 =maincpu.mw@003C688</action>
      <action>temp7 =maincpu.mw@003C68A</action>
    </script>
    <script state="run">
      <action>maincpu.mw@003C5FC=0006</action> <!-- This ROM cheat was made by nolberto82 -->
      <action>maincpu.mw@003C5FE=0000</action>
      <action>maincpu.mw@003C6B6=0000</action>
      <action>maincpu.mw@003C65C=0000</action>
      <action>maincpu.mw@003C62A=0000</action>
      <action>maincpu.mw@003C4B6=0000</action>
      <action>maincpu.mw@003C688=0009</action>
      <action>maincpu.mw@003C68A=0000</action>
    </script>
    <script state="off">
      <action>maincpu.mw@003C5FC=temp0</action>
      <action>maincpu.mw@003C5FE=temp1</action>
      <action>maincpu.mw@003C6B6=temp2</action>
      <action>maincpu.mw@003C65C=temp3</action>
      <action>maincpu.mw@003C62A=temp4</action>
      <action>maincpu.mw@003C4B6=temp5</action>
      <action>maincpu.mw@003C688=temp6</action>
      <action>maincpu.mw@003C68A=temp7</action>
    </script>
  </cheat>

  <cheat desc="Kung Lao Easier Finishing Moves">
    <script state="on">
      <action>temp0 =maincpu.mw@003D5A6</action>
      <action>temp1 =maincpu.mw@003D54A</action>
      <action>temp2 =maincpu.mw@003D51C</action>
      <action>temp3 =maincpu.mw@003D576</action>
      <action>temp4 =maincpu.mw@003D4C0</action>
      <action>temp5 =maincpu.mw@003D4EA</action>
    </script>
    <script state="run">
      <action>maincpu.mw@003D5A6=0000</action> <!-- This ROM cheat was made by nolberto82 -->
      <action>maincpu.mw@003D54A=0000</action>
      <action>maincpu.mw@003D51C=0000</action>
      <action>maincpu.mw@003D576=0000</action>
      <action>maincpu.mw@003D4C0=0000</action>
      <action>maincpu.mw@003D4EA=0000</action>
    </script>
    <script state="off">
      <action>maincpu.mw@003D5A6=temp0</action>
      <action>maincpu.mw@003D54A=temp1</action>
      <action>maincpu.mw@003D51C=temp2</action>
      <action>maincpu.mw@003D576=temp3</action>
      <action>maincpu.mw@003D4C0=temp4</action>
      <action>maincpu.mw@003D4EA=temp5</action>
    </script>
  </cheat>

  <cheat desc="Kabal Easier Finishing Moves">
    <script state="on">
      <action>temp0 =maincpu.mw@003DE4E</action>
      <action>temp1 =maincpu.mw@003DD98</action>
      <action>temp2 =maincpu.mw@003DC7A</action>
      <action>temp3 =maincpu.mw@003DE20</action>
      <action>temp4 =maincpu.mw@003DD66</action>
      <action>temp5 =maincpu.mw@003DDC2</action>
    </script>
    <script state="run">
      <action>maincpu.mw@003DE4E=0000</action> <!-- This ROM cheat was made by nolberto82 -->
      <action>maincpu.mw@003DD98=0000</action>
      <action>maincpu.mw@003DC7A=0000</action>
      <action>maincpu.mw@003DE20=0000</action>
      <action>maincpu.mw@003DD66=0000</action>
      <action>maincpu.mw@003DDC2=0000</action>
    </script>
    <script state="off">
      <action>maincpu.mw@003DE4E=temp0</action>
      <action>maincpu.mw@003DD98=temp1</action>
      <action>maincpu.mw@003DC7A=temp2</action>
      <action>maincpu.mw@003DE20=temp3</action>
      <action>maincpu.mw@003DD66=temp4</action>
      <action>maincpu.mw@003DDC2=temp5</action>
    </script>
  </cheat>

  <cheat desc="Sheeva Easier Finishing Moves">
    <script state="on">
      <action>temp0 =maincpu.mw@003D37A</action>
      <action>temp1 =maincpu.mw@003D34A</action>
      <action>temp2 =maincpu.mw@003D31C</action>
      <action>temp3 =maincpu.mw@003D402</action>
      <action>temp4 =maincpu.mw@003D45E</action>
      <action>temp5 =maincpu.mw@003D3A4</action>
      <action>temp6 =maincpu.mw@003D3A6</action>
    </script>
    <script state="run">
      <action>maincpu.mw@003D37A=0000</action> <!-- This ROM cheat was made by nolberto82 -->
      <action>maincpu.mw@003D34A=0000</action>
      <action>maincpu.mw@003D31C=0000</action>
      <action>maincpu.mw@003D402=0000</action>
      <action>maincpu.mw@003D45E=0000</action>
      <action>maincpu.mw@003D3A4=0007</action>
      <action>maincpu.mw@003D3A6=0000</action>
    </script>
    <script state="off">
      <action>maincpu.mw@003D37A=temp0</action>
      <action>maincpu.mw@003D34A=temp1</action>
      <action>maincpu.mw@003D31C=temp2</action>
      <action>maincpu.mw@003D402=temp3</action>
      <action>maincpu.mw@003D45E=temp4</action>
      <action>maincpu.mw@003D3A4=temp5</action>
      <action>maincpu.mw@003D3A6=temp6</action>
    </script>
  </cheat>

  <cheat desc="Shang Tsung Easier Finishing Moves">
    <script state="on">
      <action>temp0 =maincpu.mw@003D80E</action>
      <action>temp1 =maincpu.mw@003D83A</action>
      <action>temp2 =maincpu.mw@003D7DA</action>
      <action>temp3 =maincpu.mw@003DD38</action>
      <action>temp4 =maincpu.mw@003D896</action>
      <action>temp5 =maincpu.mw@003DB6E</action>
    </script>
    <script state="run">
      <action>maincpu.mw@003D80E=0000</action> <!-- This ROM cheat was made by nolberto82 -->
      <action>maincpu.mw@003D83A=0000</action>
      <action>maincpu.mw@003D7DA=0000</action>
      <action>maincpu.mw@003DD38=0000</action>
      <action>maincpu.mw@003D896=0000</action>
      <action>maincpu.mw@003DB6E=0000</action>
    </script>
    <script state="off">
      <action>maincpu.mw@003D80E=temp0</action>
      <action>maincpu.mw@003D83A=temp1</action>
      <action>maincpu.mw@003D7DA=temp2</action>
      <action>maincpu.mw@003DD38=temp3</action>
      <action>maincpu.mw@003D896=temp4</action>
      <action>maincpu.mw@003DB6E=temp5</action>
    </script>
  </cheat>

  <cheat desc="Liu Kang Easier Finishing Moves">
    <script state="on">
      <action>temp0 =maincpu.mw@003D696</action>
      <action>temp1 =maincpu.mw@003D662</action>
      <action>temp2 =maincpu.mw@003D638</action>
      <action>temp3 =maincpu.mw@003D71E</action>
      <action>temp4 =maincpu.mw@003D602</action>
      <action>temp5 =maincpu.mw@003D6C4</action>
    </script>
    <script state="run">
      <action>maincpu.mw@003D696=0000</action> <!-- This ROM cheat was made by nolberto82 -->
      <action>maincpu.mw@003D662=0000</action>
      <action>maincpu.mw@003D638=0000</action>
      <action>maincpu.mw@003D71E=0000</action>
      <action>maincpu.mw@003D602=0000</action>
      <action>maincpu.mw@003D6C4=0000</action>
    </script>
    <script state="off">
      <action>maincpu.mw@003D696=temp0</action>
      <action>maincpu.mw@003D662=temp1</action>
      <action>maincpu.mw@003D638=temp2</action>
      <action>maincpu.mw@003D71E=temp3</action>
      <action>maincpu.mw@003D602=temp4</action>
      <action>maincpu.mw@003D6C4=temp5</action>
    </script>
  </cheat>

  <cheat desc="Smoke Easier Finishing Moves">
    <script state="on">
      <action>temp0 =maincpu.mw@003C284</action>
      <action>temp1 =maincpu.mw@003C252</action>
      <action>temp2 =maincpu.mw@003C30E</action>
      <action>temp3 =maincpu.mw@003C2DE</action>
      <action>temp4 =maincpu.mw@003C2B4</action>
      <action>temp5 =maincpu.mw@003BF6E</action>
    </script>
    <script state="run">
      <action>maincpu.mw@003C284=0000</action> <!-- This ROM cheat was made by nolberto82 -->
      <action>maincpu.mw@003C252=0000</action>
      <action>maincpu.mw@003C30E=0000</action>
      <action>maincpu.mw@003C2DE=0000</action>
      <action>maincpu.mw@003C2B4=0000</action>
      <action>maincpu.mw@003BF6E=0000</action>
    </script>
    <script state="off">
      <action>maincpu.mw@003C284=temp0</action>
      <action>maincpu.mw@003C252=temp1</action>
      <action>maincpu.mw@003C30E=temp2</action>
      <action>maincpu.mw@003C2DE=temp3</action>
      <action>maincpu.mw@003C2B4=temp4</action>
      <action>maincpu.mw@003BF6E=temp5</action>
    </script>
  </cheat>

  <cheat desc="Human Smoke Easier Finishing Moves">
    <script state="on">
      <action>temp0 =maincpu.mw@003A54C</action>
      <action>temp1 =maincpu.mw@003B53A</action>
      <action>temp2 =maincpu.mw@003B596</action>
    </script>
    <script state="run">
      <action>maincpu.mw@003A54C=0000</action> <!-- This ROM cheat was made by nolberto82 -->
      <action>maincpu.mw@003B53A=0000</action>
      <action>maincpu.mw@003B596=0000</action>
    </script>
    <script state="off">
      <action>maincpu.mw@003A54C=temp0</action>
      <action>maincpu.mw@003B53A=temp1</action>
      <action>maincpu.mw@003B596=temp2</action>
    </script>
  </cheat>

  <cheat desc="Bloody Floors"> <comment>Increases the duration of blood splatters on the floor.</comment>
    <script state="run">
      <action>maincpu.mw@00625E6=0100</action> <!-- This ROM cheat was made by Abystus -->
    </script>
    <script state="off">
      <action>maincpu.mw@00625E6=000C</action>
    </script>
  </cheat>

  <cheat desc="Free Fly Camera"> <comment>Use the Player 1 joystick to control the camera. Joystick movement input will be disabled. Life bars will be hidden.</comment>
    <script state="run">
      <action>
        maincpu.mw@00009D2=C080, maincpu.mw@00009D4=5000, maincpu.mw@00009D6=FFDF, maincpu.mw@00292A6=C002, maincpu.mw@000461A=5600,
        maincpu.mw@00BEA00=098F, maincpu.mw@00BEA02=F800, maincpu.mw@00BEA04=01E0, maincpu.mw@00BEA06=5621, maincpu.mw@00BEA08=0581,
        maincpu.mw@00BEA0A=2120, maincpu.mw@00BEA0C=0106, maincpu.mw@00BEA0E=07E0, maincpu.mw@00BEA10=FF80, maincpu.mw@00BEA12=0187,
        maincpu.mw@00BEA14= B80, maincpu.mw@00BEA16=FFF0, maincpu.mw@00BEA18=FFFF, maincpu.mw@00BEA1A=07A1, maincpu.mw@00BEA1C=D8A0,
        maincpu.mw@00BEA1E=0105, maincpu.mw@00BEA20=07A2, maincpu.mw@00BEA22=DAE0, maincpu.mw@00BEA24=0105, maincpu.mw@00BEA26=09E3,
        maincpu.mw@00BEA28=D8A0, maincpu.mw@00BEA2A=0105, maincpu.mw@00BEA2C=09E4, maincpu.mw@00BEA2E=DAE0, maincpu.mw@00BEA30=0105,
        maincpu.mw@00BEA32= B40, maincpu.mw@00BEA34=FFF1, maincpu.mw@00BEA36=CB02, maincpu.mw@00BEA38=0D3F, maincpu.mw@00BEA3A=0031,
        maincpu.mw@00BEA3C= B40, maincpu.mw@00BEA3E=FFF2, maincpu.mw@00BEA40=CB02, maincpu.mw@00BEA42=0D3F, maincpu.mw@00BEA44=002F,
        maincpu.mw@00BEA46= B40, maincpu.mw@00BEA48=FFF4, maincpu.mw@00BEA4A=CB02, maincpu.mw@00BEA4C=0D3F, maincpu.mw@00BEA4E=002D,
        maincpu.mw@00BEA50= B40, maincpu.mw@00BEA52=FFF8, maincpu.mw@00BEA54=CB02, maincpu.mw@00BEA56=0D3F, maincpu.mw@00BEA58=002B,
        maincpu.mw@00BEA5A= B40, maincpu.mw@00BEA5C=FFF5, maincpu.mw@00BEA5E=CB04, maincpu.mw@00BEA60=0D3F, maincpu.mw@00BEA62=001D,
        maincpu.mw@00BEA64=0D3F, maincpu.mw@00BEA66=0021, maincpu.mw@00BEA68= B40, maincpu.mw@00BEA6A=FFF9, maincpu.mw@00BEA6C=CB04,
        maincpu.mw@00BEA6E=0D3F, maincpu.mw@00BEA70=0016, maincpu.mw@00BEA72=0D3F, maincpu.mw@00BEA74=001D, maincpu.mw@00BEA76= B40,
        maincpu.mw@00BEA78=FFF6, maincpu.mw@00BEA7A=CB04, maincpu.mw@00BEA7C=0D3F, maincpu.mw@00BEA7E=0012, maincpu.mw@00BEA80=0D3F,
        maincpu.mw@00BEA82=0013, maincpu.mw@00BEA84= B40, maincpu.mw@00BEA86=FFFA, maincpu.mw@00BEA88=CB04, maincpu.mw@00BEA8A=0D3F,
        maincpu.mw@00BEA8C=000B, maincpu.mw@00BEA8E=0D3F, maincpu.mw@00BEA90=000F, maincpu.mw@00BEA92=01C0, maincpu.mw@00BEA94=09AF,
        maincpu.mw@00BEA96=001F, maincpu.mw@00BEA98=C080, maincpu.mw@00BEA9A=4EC0, maincpu.mw@00BEA9C=FF80, maincpu.mw@00BEA9E=14A1,
        maincpu.mw@00BEAA0=8223, maincpu.mw@00BEAA2=0960, maincpu.mw@00BEAA4=10A1, maincpu.mw@00BEAA6=8223, maincpu.mw@00BEAA8=0960,
        maincpu.mw@00BEAAA=14A2, maincpu.mw@00BEAAC=8244, maincpu.mw@00BEAAE=0960, maincpu.mw@00BEAB0=10A2, maincpu.mw@00BEAB2=8244,
        maincpu.mw@00BEAB4=0960
      </action> <!-- This ROM cheat was made by Abystus -->
    </script>
    <script state="off">
      <action>maincpu.mw@00009D2=0784, maincpu.mw@00009D4=D890, maincpu.mw@00009D6=0105, maincpu.mw@00292A6=0585, maincpu.mw@000461A=03E0</action>
    </script>
  </cheat>
  
  <cheat desc="FIX-Stages (less repeated + Noob's D./Blue Portal included)">
    <script state="run">
      <action>maincpu.mw@0220C=0010</action> <!-- This ROM cheat was made by INVorig -->
      <action>maincpu.mw@0220E=000C</action>
      <action>maincpu.mw@02210=000D</action>
      <action>maincpu.mw@02212=000E</action>
      <action>maincpu.mw@02214=000B</action>
      <action>maincpu.mw@02216=0000</action>
      <action>maincpu.mw@02218=0001</action>
      <action>maincpu.mw@0221A=0018</action>
      <action>maincpu.mw@0221C=0003</action>
      <action>maincpu.mw@0221E=0004</action>
      <action>maincpu.mw@02220=0005</action>
      <action>maincpu.mw@02222=0006</action>
      <action>maincpu.mw@02224=0007</action>
      <action>maincpu.mw@02226=0008</action>
      <action>maincpu.mw@02228=0009</action>
      <action>maincpu.mw@0222A=000A</action>
      <action>maincpu.mw@0222C=0010</action>
      <action>maincpu.mw@0222E=000C</action>
      <action>maincpu.mw@02230=0002</action>
      <action>maincpu.mw@02232=000B</action>
    </script>
    <script state="off">
      <action>maincpu.mw@0220C=0010</action>
      <action>maincpu.mw@0220E=000C</action>
      <action>maincpu.mw@02210=000E</action>
      <action>maincpu.mw@02212=000B</action>
      <action>maincpu.mw@02214=000D</action>
      <action>maincpu.mw@02216=000C</action>
      <action>maincpu.mw@02218=000E</action>
      <action>maincpu.mw@0221A=000B</action>
      <action>maincpu.mw@0221C=000D</action>
      <action>maincpu.mw@0221E=0000</action>
      <action>maincpu.mw@02220=0001</action>
      <action>maincpu.mw@02222=0002</action>
      <action>maincpu.mw@02224=0003</action>
      <action>maincpu.mw@02226=0004</action>
      <action>maincpu.mw@02228=0005</action>
      <action>maincpu.mw@0222A=0006</action>
      <action>maincpu.mw@0222C=0007</action>
      <action>maincpu.mw@0222E=0008</action>
      <action>maincpu.mw@02230=0009</action>
      <action>maincpu.mw@02232=000A</action>
    </script>
  </cheat>

  <cheat desc="Select Stage-plan Position"> <comment>Best activated in battle (first battle is unaffected)</comment>
    <parameter>
      <item value="0x13">00</item>
      <item value="0x00">01</item>
      <item value="0x01">02</item>
      <item value="0x02">03</item>
      <item value="0x03">04</item>
      <item value="0x04">05</item>
      <item value="0x05">06</item>
      <item value="0x06">07</item>
      <item value="0x07">08</item>
      <item value="0x08">09</item>
      <item value="0x09">10</item>
      <item value="0x0A">11</item>
      <item value="0x0B">12</item>
      <item value="0x0C">13</item>
      <item value="0x0D">14</item>
      <item value="0x0E">15</item>
      <item value="0x0F">16</item>
      <item value="0x10">17</item>
      <item value="0x11">18</item>
      <item value="0x12">19</item>
    </parameter>
    <script state="change">
      <action>maincpu.pb@1063170=param</action>
    </script>
  </cheat>

  <cheat desc="FIX-Restore Attraction Mode"> <comment>All 'finished' characters are displayed (Smoke and Hidden are without text)</comment> <!-- This ROM cheat was made by INVorig -->
    <script state="run">
      <!-- (XML ROM address) * 8 + FF800000 = (TMS34010 real address) -->
      <!-- zB. FF8DF000: C011 JR FF8DF120h , direct jump forward (xxxx)=1 (xxxx)=1 (xxxx)=1  etc. -->
      <!-- zB. FF8DF120: C080 BA10 FFA0   jump to this address FFA0BA10h  -->
      <action>maincpu.mw@0037B9C=C080, maincpu.mw@0037B9E=5000, maincpu.mw@0037BA0=FFE0</action> <!-- Display 'all' Characters (jump to code cave) -->
      <action>maincpu.mw@00C0A00=1A40</action> <!-- Restore the Attraction Mode (code cave) -->
      <action>maincpu.mw@00C0A02=0147</action>
      <action>maincpu.mw@00C0A04= B07</action>
      <action>maincpu.mw@00C0A06=0060</action>
      <action>maincpu.mw@00C0A08=A2EC</action>
      <action>maincpu.mw@00C0A0A=C080</action>
      <action>maincpu.mw@00C0A0C=1860</action>
      <action>maincpu.mw@00C0A0E=FF9C</action>
      <action>maincpu.mw@00C0A10=0147</action>
      <action>maincpu.mw@00C0A12= B07</action>
      <action>maincpu.mw@00C0A14=0060</action>
      <action>maincpu.mw@00C0A16=A2EC</action>
      <action>maincpu.mw@00C0A18=C080</action>
      <action>maincpu.mw@00C0A1A=8EC0</action>
      <action>maincpu.mw@00C0A1C=FFB6</action>
      <action>maincpu.mw@00C0A1E=0147</action>
      <action>maincpu.mw@00C0A20= B07</action>
      <action>maincpu.mw@00C0A22=0060</action>
      <action>maincpu.mw@00C0A24=A2EC</action>
      <action>maincpu.mw@00C0A26=C080</action>
      <action>maincpu.mw@00C0A28=0440</action>
      <action>maincpu.mw@00C0A2A=FF9C</action>
      <action>maincpu.mw@00C0A2C=1A60</action>
      <action>maincpu.mw@00C0A2E=0147</action>
      <action>maincpu.mw@00C0A30= B07</action>
      <action>maincpu.mw@00C0A32=0060</action>
      <action>maincpu.mw@00C0A34=A2EC</action>
      <action>maincpu.mw@00C0A36=C080</action>
      <action>maincpu.mw@00C0A38=1860</action>
      <action>maincpu.mw@00C0A3A=FF9C</action>
      <action>maincpu.mw@00C0A3C=0147</action>
      <action>maincpu.mw@00C0A3E= B07</action>
      <action>maincpu.mw@00C0A40=0060</action>
      <action>maincpu.mw@00C0A42=A2EC</action>
      <action>maincpu.mw@00C0A44=C080</action>
      <action>maincpu.mw@00C0A46=1860</action>
      <action>maincpu.mw@00C0A48=FF9C</action>
      <action>maincpu.mw@00C0A4A=1820</action>
      <action>maincpu.mw@00C0A4C=0147</action>
      <action>maincpu.mw@00C0A4E= B07</action>
      <action>maincpu.mw@00C0A50=0060</action>
      <action>maincpu.mw@00C0A52=A2EC</action>
      <action>maincpu.mw@00C0A54=C080</action>
      <action>maincpu.mw@00C0A56=1860</action>
      <action>maincpu.mw@00C0A58=FF9C</action>
      <action>maincpu.mw@00C0A5A=1860</action>
      <action>maincpu.mw@00C0A5C=A20C</action>
      <action>maincpu.mw@00C0A5E=0147</action>
      <action>maincpu.mw@00C0A60= B07</action>
      <action>maincpu.mw@00C0A62=0060</action>
      <action>maincpu.mw@00C0A64=A2EC</action>
      <action>maincpu.mw@00C0A66=C080</action>
      <action>maincpu.mw@00C0A68=FB10</action>
      <action>maincpu.mw@00C0A6A=FF9B</action>
      <action>maincpu.mw@00C0A6C=0147</action>
      <action>maincpu.mw@00C0A6E= B07</action>
      <action>maincpu.mw@00C0A70=0060</action>
      <action>maincpu.mw@00C0A72=A2EC</action>
      <action>maincpu.mw@00C0A74=C080</action>
      <action>maincpu.mw@00C0A76=FEC0</action>
      <action>maincpu.mw@00C0A78=FF9B</action>
      <action>maincpu.mw@00C0A7A=0D5F</action>
      <action>maincpu.mw@00C0A7C=26A0</action>
      <action>maincpu.mw@00C0A7E=FF9B</action>
      <action>maincpu.mw@00C0A80=0147</action>
      <action>maincpu.mw@00C0A82= B07</action>
      <action>maincpu.mw@00C0A84=0060</action>
      <action>maincpu.mw@00C0A86=A2EC</action>
      <action>maincpu.mw@00C0A88=C080</action>
      <action>maincpu.mw@00C0A8A=DF80</action>
      <action>maincpu.mw@00C0A8C=FF9B</action>
      <action>maincpu.mw@00C0A8E=0147</action>
      <action>maincpu.mw@00C0A90= B07</action>
      <action>maincpu.mw@00C0A92=0060</action>
      <action>maincpu.mw@00C0A94=A2EC</action>
      <action>maincpu.mw@00C0A96=C080</action>
      <action>maincpu.mw@00C0A98=EED0</action>
      <action>maincpu.mw@00C0A9A=FF9B</action>
      <action>maincpu.mw@00C0A9C=0147</action>
      <action>maincpu.mw@00C0A9E= B07</action>
      <action>maincpu.mw@00C0AA0=0060</action>
      <action>maincpu.mw@00C0AA2=A2EC</action>
      <action>maincpu.mw@00C0AA4=C080</action>
      <action>maincpu.mw@00C0AA6=0440</action>
      <action>maincpu.mw@00C0AA8=FF9C</action>
      <action>maincpu.mw@00C0AAA=1840</action>
      <action>maincpu.mw@00C0AAC=0147</action>
      <action>maincpu.mw@00C0AAE= B07</action>
      <action>maincpu.mw@00C0AB0=0060</action>
      <action>maincpu.mw@00C0AB2=A2EC</action>
      <action>maincpu.mw@00C0AB4=C080</action>
      <action>maincpu.mw@00C0AB6=1860</action>
      <action>maincpu.mw@00C0AB8=FF9C</action>
      <action>maincpu.mw@00C0ABA=1860</action>
      <action>maincpu.mw@00C0ABC=0147</action>
      <action>maincpu.mw@00C0ABE= B07</action>
      <action>maincpu.mw@00C0AC0=0060</action>
      <action>maincpu.mw@00C0AC2=A2EC</action>
      <action>maincpu.mw@00C0AC4=C080</action>
      <action>maincpu.mw@00C0AC6=1860</action>
      <action>maincpu.mw@00C0AC8=FF9C</action>
      <action>maincpu.mw@00C0ACA=1880</action>
      <action>maincpu.mw@00C0ACC=0147</action>
      <action>maincpu.mw@00C0ACE= B07</action>
      <action>maincpu.mw@00C0AD0=0060</action>
      <action>maincpu.mw@00C0AD2=A2EC</action>
      <action>maincpu.mw@00C0AD4=C080</action>
      <action>maincpu.mw@00C0AD6=1860</action>
      <action>maincpu.mw@00C0AD8=FF9C</action>
      <action>maincpu.mw@00C0ADA=0147</action>
      <action>maincpu.mw@00C0ADC= B07</action>
      <action>maincpu.mw@00C0ADE=0060</action>
      <action>maincpu.mw@00C0AE0=A2EC</action>
      <action>maincpu.mw@00C0AE2=C080</action>
      <action>maincpu.mw@00C0AE4=8EC0</action>
      <action>maincpu.mw@00C0AE6=FFB6</action>
      <action>maincpu.mw@00C0AE8=0147</action>
      <action>maincpu.mw@00C0AEA= B07</action>
      <action>maincpu.mw@00C0AEC=0060</action>
      <action>maincpu.mw@00C0AEE=A2EC</action>
      <action>maincpu.mw@00C0AF0=C080</action>
      <action>maincpu.mw@00C0AF2=0440</action>
      <action>maincpu.mw@00C0AF4=FF9C</action>
      <action>maincpu.mw@00C0AF6=18A0</action>
      <action>maincpu.mw@00C0AF8=0147</action>
      <action>maincpu.mw@00C0AFA= B07</action>
      <action>maincpu.mw@00C0AFC=0060</action>
      <action>maincpu.mw@00C0AFE=A2EC</action>
      <action>maincpu.mw@00C0B00=C080</action>
      <action>maincpu.mw@00C0B02=1860</action>
      <action>maincpu.mw@00C0B04=FF9C</action>
      <action>maincpu.mw@00C0B06=18C0</action>
      <action>maincpu.mw@00C0B08=0147</action>
      <action>maincpu.mw@00C0B0A= B07</action>
      <action>maincpu.mw@00C0B0C=0060</action>
      <action>maincpu.mw@00C0B0E=A2EC</action>
      <action>maincpu.mw@00C0B10=C080</action>
      <action>maincpu.mw@00C0B12=1860</action>
      <action>maincpu.mw@00C0B14=FF9C</action>
      <action>maincpu.mw@00C0B16=18E0</action>
      <action>maincpu.mw@00C0B18=0147</action>
      <action>maincpu.mw@00C0B1A= B07</action>
      <action>maincpu.mw@00C0B1C=0060</action>
      <action>maincpu.mw@00C0B1E=A2EC</action>
      <action>maincpu.mw@00C0B20=C080</action>
      <action>maincpu.mw@00C0B22=1860</action>
      <action>maincpu.mw@00C0B24=FF9C</action>
      <action>maincpu.mw@00C0B26=1860</action>
      <action>maincpu.mw@00C0B28=A20C</action>
      <action>maincpu.mw@00C0B2A=0147</action>
      <action>maincpu.mw@00C0B2C= B07</action>
      <action>maincpu.mw@00C0B2E=0060</action>
      <action>maincpu.mw@00C0B30=A2EC</action>
      <action>maincpu.mw@00C0B32=C080</action>
      <action>maincpu.mw@00C0B34=FB10</action>
      <action>maincpu.mw@00C0B36=FF9B</action>
      <action>maincpu.mw@00C0B38=0147</action>
      <action>maincpu.mw@00C0B3A= B07</action>
      <action>maincpu.mw@00C0B3C=0060</action>
      <action>maincpu.mw@00C0B3E=A2EC</action>
      <action>maincpu.mw@00C0B40=C080</action>
      <action>maincpu.mw@00C0B42=FEC0</action>
      <action>maincpu.mw@00C0B44=FF9B</action>
      <action>maincpu.mw@00C0B46=0D5F</action>
      <action>maincpu.mw@00C0B48=26A0</action>
      <action>maincpu.mw@00C0B4A=FF9B</action>
      <action>maincpu.mw@00C0B4C=0147</action>
      <action>maincpu.mw@00C0B4E= B07</action>
      <action>maincpu.mw@00C0B50=0060</action>
      <action>maincpu.mw@00C0B52=A2EC</action>
      <action>maincpu.mw@00C0B54=C080</action>
      <action>maincpu.mw@00C0B56=DF80</action>
      <action>maincpu.mw@00C0B58=FF9B</action>
      <action>maincpu.mw@00C0B5A=0147</action>
      <action>maincpu.mw@00C0B5C= B07</action>
      <action>maincpu.mw@00C0B5E=0060</action>
      <action>maincpu.mw@00C0B60=A2EC</action>
      <action>maincpu.mw@00C0B62=C080</action>
      <action>maincpu.mw@00C0B64=EED0</action>
      <action>maincpu.mw@00C0B66=FF9B</action>
      <action>maincpu.mw@00C0B68=0147</action>
      <action>maincpu.mw@00C0B6A= B07</action>
      <action>maincpu.mw@00C0B6C=0060</action>
      <action>maincpu.mw@00C0B6E=A2EC</action>
      <action>maincpu.mw@00C0B70=C080</action>
      <action>maincpu.mw@00C0B72=0440</action>
      <action>maincpu.mw@00C0B74=FF9C</action>
      <action>maincpu.mw@00C0B76=1900</action>
      <action>maincpu.mw@00C0B78=0147</action>
      <action>maincpu.mw@00C0B7A= B07</action>
      <action>maincpu.mw@00C0B7C=0060</action>
      <action>maincpu.mw@00C0B7E=A2EC</action>
      <action>maincpu.mw@00C0B80=C080</action>
      <action>maincpu.mw@00C0B82=1860</action>
      <action>maincpu.mw@00C0B84=FF9C</action>
      <action>maincpu.mw@00C0B86=1920</action>
      <action>maincpu.mw@00C0B88=0147</action>
      <action>maincpu.mw@00C0B8A= B07</action>
      <action>maincpu.mw@00C0B8C=0060</action>
      <action>maincpu.mw@00C0B8E=A2EC</action>
      <action>maincpu.mw@00C0B90=C080</action>
      <action>maincpu.mw@00C0B92=1860</action>
      <action>maincpu.mw@00C0B94=FF9C</action>
      <action>maincpu.mw@00C0B96=1940</action>
      <action>maincpu.mw@00C0B98=0147</action>
      <action>maincpu.mw@00C0B9A= B07</action>
      <action>maincpu.mw@00C0B9C=0060</action>
      <action>maincpu.mw@00C0B9E=A2EC</action>
      <action>maincpu.mw@00C0BA0=C080</action>
      <action>maincpu.mw@00C0BA2=1860</action>
      <action>maincpu.mw@00C0BA4=FF9C</action>
      <action>maincpu.mw@00C0BA6=0147</action>
      <action>maincpu.mw@00C0BA8= B07</action>
      <action>maincpu.mw@00C0BAA=0060</action>
      <action>maincpu.mw@00C0BAC=A2EC</action>
      <action>maincpu.mw@00C0BAE=C080</action>
      <action>maincpu.mw@00C0BB0=8EC0</action>
      <action>maincpu.mw@00C0BB2=FFB6</action>
      <action>maincpu.mw@00C0BB4=0147</action>
      <action>maincpu.mw@00C0BB6= B07</action>
      <action>maincpu.mw@00C0BB8=0060</action>
      <action>maincpu.mw@00C0BBA=A2EC</action>
      <action>maincpu.mw@00C0BBC=C080</action>
      <action>maincpu.mw@00C0BBE=0440</action>
      <action>maincpu.mw@00C0BC0=FF9C</action>
      <action>maincpu.mw@00C0BC2=1960</action>
      <action>maincpu.mw@00C0BC4=0147</action>
      <action>maincpu.mw@00C0BC6= B07</action>
      <action>maincpu.mw@00C0BC8=0060</action>
      <action>maincpu.mw@00C0BCA=A2EC</action>
      <action>maincpu.mw@00C0BCC=C080</action>
      <action>maincpu.mw@00C0BCE=1860</action>
      <action>maincpu.mw@00C0BD0=FF9C</action>
      <action>maincpu.mw@00C0BD2=1980</action>
      <action>maincpu.mw@00C0BD4=0147</action>
      <action>maincpu.mw@00C0BD6= B07</action>
      <action>maincpu.mw@00C0BD8=0060</action>
      <action>maincpu.mw@00C0BDA=A2EC</action>
      <action>maincpu.mw@00C0BDC=C080</action>
      <action>maincpu.mw@00C0BDE=1860</action>
      <action>maincpu.mw@00C0BE0=FF9C</action>
      <action>maincpu.mw@00C0BE2=19A0</action>
      <action>maincpu.mw@00C0BE4=0147</action>
      <action>maincpu.mw@00C0BE6= B07</action>
      <action>maincpu.mw@00C0BE8=0060</action>
      <action>maincpu.mw@00C0BEA=A2EC</action>
      <action>maincpu.mw@00C0BEC=C080</action>
      <action>maincpu.mw@00C0BEE=1860</action>
      <action>maincpu.mw@00C0BF0=FF9C</action>
      <action>maincpu.mw@00C0BF2=C080</action>
      <action>maincpu.mw@00C0BF4=6280</action>
      <action>maincpu.mw@00C0BF6=FFE0</action>
      <action>maincpu.mw@00C0C50=1860</action>
      <action>maincpu.mw@00C0C52=A20C</action>
      <action>maincpu.mw@00C0C54=0147</action>
      <action>maincpu.mw@00C0C56= B07</action>
      <action>maincpu.mw@00C0C58=0060</action>
      <action>maincpu.mw@00C0C5A=A2EC</action>
      <action>maincpu.mw@00C0C5C=C080</action>
      <action>maincpu.mw@00C0C5E=FB10</action>
      <action>maincpu.mw@00C0C60=FF9B</action>
      <action>maincpu.mw@00C0C62=0147</action>
      <action>maincpu.mw@00C0C64= B07</action>
      <action>maincpu.mw@00C0C66=0060</action>
      <action>maincpu.mw@00C0C68=A2EC</action>
      <action>maincpu.mw@00C0C6A=C080</action>
      <action>maincpu.mw@00C0C6C=FEC0</action>
      <action>maincpu.mw@00C0C6E=FF9B</action>
      <action>maincpu.mw@00C0C70=0D5F</action>
      <action>maincpu.mw@00C0C72=26A0</action>
      <action>maincpu.mw@00C0C74=FF9B</action>
      <action>maincpu.mw@00C0C76=0147</action>
      <action>maincpu.mw@00C0C78= B07</action>
      <action>maincpu.mw@00C0C7A=0060</action>
      <action>maincpu.mw@00C0C7C=A2EC</action>
      <action>maincpu.mw@00C0C7E=C080</action>
      <action>maincpu.mw@00C0C80=DF80</action>
      <action>maincpu.mw@00C0C82=FF9B</action>
      <action>maincpu.mw@00C0C84=0147</action>
      <action>maincpu.mw@00C0C86= B07</action>
      <action>maincpu.mw@00C0C88=0060</action>
      <action>maincpu.mw@00C0C8A=A2EC</action>
      <action>maincpu.mw@00C0C8C=C080</action>
      <action>maincpu.mw@00C0C8E=EED0</action>
      <action>maincpu.mw@00C0C90=FF9B</action>
      <action>maincpu.mw@00C0C92=0147</action>
      <action>maincpu.mw@00C0C94= B07</action>
      <action>maincpu.mw@00C0C96=0060</action>
      <action>maincpu.mw@00C0C98=A2EC</action>
      <action>maincpu.mw@00C0C9A=C080</action>
      <action>maincpu.mw@00C0C9C=0440</action>
      <action>maincpu.mw@00C0C9E=FF9C</action>
      <action>maincpu.mw@00C0CA0=19C0</action>
      <action>maincpu.mw@00C0CA2=0147</action>
      <action>maincpu.mw@00C0CA4= B07</action>
      <action>maincpu.mw@00C0CA6=0060</action>
      <action>maincpu.mw@00C0CA8=A2EC</action>
      <action>maincpu.mw@00C0CAA=C080</action>
      <action>maincpu.mw@00C0CAC=1860</action>
      <action>maincpu.mw@00C0CAE=FF9C</action>
      <action>maincpu.mw@00C0CB0=1A20</action>
      <action>maincpu.mw@00C0CB2=0147</action>
      <action>maincpu.mw@00C0CB4= B07</action>
      <action>maincpu.mw@00C0CB6=0060</action>
      <action>maincpu.mw@00C0CB8=A2EC</action>
      <action>maincpu.mw@00C0CBA=C080</action>
      <action>maincpu.mw@00C0CBC=1860</action>
      <action>maincpu.mw@00C0CBE=FF9C</action>
      <action>maincpu.mw@00C0CC0=1A80</action>
      <action>maincpu.mw@00C0CC2=0147</action>
      <action>maincpu.mw@00C0CC4= B07</action>
      <action>maincpu.mw@00C0CC6=0060</action>
      <action>maincpu.mw@00C0CC8=A2EC</action>
      <action>maincpu.mw@00C0CCA=C080</action>
      <action>maincpu.mw@00C0CCC=1860</action>
      <action>maincpu.mw@00C0CCE=FF9C</action>
      <action>maincpu.mw@00C0CD0=0147</action>
      <action>maincpu.mw@00C0CD2= B07</action>
      <action>maincpu.mw@00C0CD4=0060</action>
      <action>maincpu.mw@00C0CD6=A2EC</action>
      <action>maincpu.mw@00C0CD8=C080</action>
      <action>maincpu.mw@00C0CDA=8EC0</action>
      <action>maincpu.mw@00C0CDC=FFB6</action>
      <action>maincpu.mw@00C0CDE=0147</action>
      <action>maincpu.mw@00C0CE0= B07</action>
      <action>maincpu.mw@00C0CE2=0060</action>
      <action>maincpu.mw@00C0CE4=A2EC</action>
      <action>maincpu.mw@00C0CE6=C080</action>
      <action>maincpu.mw@00C0CE8=0440</action>
      <action>maincpu.mw@00C0CEA=FF9C</action>
      <action>maincpu.mw@00C0CEC=1AA0</action>
      <action>maincpu.mw@00C0CEE=0147</action>
      <action>maincpu.mw@00C0CF0= B07</action>
      <action>maincpu.mw@00C0CF2=0060</action>
      <action>maincpu.mw@00C0CF4=A2EC</action>
      <action>maincpu.mw@00C0CF6=C080</action>
      <action>maincpu.mw@00C0CF8=1860</action>
      <action>maincpu.mw@00C0CFA=FF9C</action>
      <action>maincpu.mw@00C0CFC=1AC0</action>
      <action>maincpu.mw@00C0CFE=0147</action>
      <action>maincpu.mw@00C0D00= B07</action>
      <action>maincpu.mw@00C0D02=0060</action>
      <action>maincpu.mw@00C0D04=A2EC</action>
      <action>maincpu.mw@00C0D06=C080</action>
      <action>maincpu.mw@00C0D08=1860</action>
      <action>maincpu.mw@00C0D0A=FF9C</action>
      <action>maincpu.mw@00C0D0C=C080</action>
      <action>maincpu.mw@00C0D0E=DEC0</action>
      <action>maincpu.mw@00C0D10=FF9B</action>
      <action>maincpu.mw@0038B40=6E5C</action> <!-- minor Text fixes  SONYA -->
      <action>maincpu.mw@0038B42=4641</action>
      <action>maincpu.mw@0038B44=4554</action>
      <action>maincpu.mw@0038B46=2052</action>
      <action>maincpu.mw@0038B5A=5C20</action>
      <action>maincpu.mw@0038B5C=536E</action>
      <action>maincpu.mw@0038B5E=4548</action>
      <action>maincpu.mw@0038B60=4120</action>
      <action>maincpu.mw@0038B62=444E</action>
      <action>maincpu.mw@0038B64=4A20</action>
      <action>maincpu.mw@0038B66=5841</action>
      <action>maincpu.mw@0038B68=5420</action>
      <action>maincpu.mw@0038B6A=5952</action>
      <action>maincpu.mw@0038B6C=5420</action>
      <action>maincpu.mw@0038B6E=204F</action>
      <action>maincpu.mw@0038B70=4157</action>
      <action>maincpu.mw@0038B72=4E52</action>
      <action>maincpu.mw@0038B74=6E5C</action>
      <action>maincpu.mw@0038B76=4854</action>
      <action>maincpu.mw@0038B78=2045</action>
      <action>maincpu.mw@0038B7A=2E55</action>
      <action>maincpu.mw@0038B7C=2E53</action>
      <action>maincpu.mw@0038B8F=6E5C</action>
      <action>maincpu.mw@0038B91=4F4C</action>
      <action>maincpu.mw@0038B93=4D4F</action>
      <action>maincpu.mw@0038B95=4E49</action>
      <action>maincpu.mw@0038B97=2047</action>
      <action>maincpu.mw@0038BA9=6E5C</action>
      <action>maincpu.mw@0038BAB=414C</action>
      <action>maincpu.mw@0038BAD=4B43</action>
      <action>maincpu.mw@0038BAF=4E49</action>
      <action>maincpu.mw@0038BB1=2047</action>
      <action>maincpu.mw@0039730=5C48</action> <!-- SHANG TSUNG -->
      <action>maincpu.mw@0039732=546E</action>
      <action>maincpu.mw@0039734=554F</action>
      <action>maincpu.mw@0039736=4E52</action>
      <action>maincpu.mw@0039738=4D41</action>
      <action>maincpu.mw@003973A=4E45</action>
      <action>maincpu.mw@003973C=2054</action>
      <action>maincpu.mw@003973E=4142</action>
      <action>maincpu.mw@0039740=5454</action>
      <action>maincpu.mw@0039742=454C</action>
      <action>maincpu.mw@0039744=202E</action>
      <action>maincpu.mw@0039746=5C20</action>
      <action>maincpu.mw@0039748=426E</action>
      <action>maincpu.mw@003974A=5455</action>
      <action>maincpu.mw@003974C=5420</action>
      <action>maincpu.mw@003974E=4548</action>
      <action>maincpu.mw@0039750=4520</action>
      <action>maincpu.mw@0039752=4556</action>
      <action>maincpu.mw@0039754=2052</action>
      <action>maincpu.mw@003975E=6E5C</action>
      <action>maincpu.mw@0039760=5354</action>
      <action>maincpu.mw@0039762=4E55</action>
      <action>maincpu.mw@0039764=2047</action>
      <action>maincpu.mw@0039766=5349</action>
      <action>maincpu.mw@0039768=4920</action>
      <action>maincpu.mw@003976A=534E</action>
      <action>maincpu.mw@003976C=5254</action>
      <action>maincpu.mw@003976E=4D55</action>
      <action>maincpu.mw@0039770=4E45</action>
      <action>maincpu.mw@0039772=4154</action>
      <action>maincpu.mw@0039774=204C</action>
      <action>maincpu.mw@0039776=4E49</action>
      <action>maincpu.mw@0039778=2020</action>
      <action>maincpu.mw@003977A=2020</action>
      <action>maincpu.mw@003977C=5C20</action>
      <action>maincpu.mw@003977E=4B6E</action>
      <action>maincpu.mw@0039784=2053</action>
      <action>maincpu.mw@0039786=4F43</action>
      <action>maincpu.mw@0039788=514E</action>
      <action>maincpu.mw@003978A=4555</action>
      <action>maincpu.mw@003978C=5453</action>
      <action>maincpu.mw@003978E=4F20</action>
      <action>maincpu.mw@0039790=2046</action>
      <action>maincpu.mw@0039792=4145</action>
      <action>maincpu.mw@0039794=5452</action>
      <action>maincpu.mw@0039796=2E48</action>
      <action>maincpu.mw@0039798=5C20</action>
      <action>maincpu.mw@003979A=486E</action>
      <action>maincpu.mw@003979C=2045</action>
      <action>maincpu.mw@003979E=4148</action>
      <action>maincpu.mw@00397A0=2053</action>
      <action>maincpu.mw@00397B2=6E5C</action>
      <action>maincpu.mw@00397B4=4F4D</action>
      <action>maincpu.mw@00397B6=4552</action>
      <action>maincpu.mw@00397B8=5020</action>
      <action>maincpu.mw@00389F3=6E5C</action> <!-- KANO -->
      <action>maincpu.mw@00389F5=4741</action>
      <action>maincpu.mw@00389F7=4941</action>
      <action>maincpu.mw@00389F9=204E</action>
      <action>maincpu.mw@0038A0D=6E5C</action>
      <action>maincpu.mw@0038A0F=4F53</action>
      <action>maincpu.mw@0038A11=594E</action>
      <action>maincpu.mw@0038A13=2E41</action>
      <action>maincpu.mw@0038A15=4220</action>
      <action>maincpu.mw@0038A28=2020</action>
      <action>maincpu.mw@0038A2A=2020</action>
      <action>maincpu.mw@00391D3=6E5C</action> <!-- SEKTOR -->
      <action>maincpu.mw@00391D5=4548</action>
      <action>maincpu.mw@00391D7=4820</action>
      <action>maincpu.mw@0039868=2D52</action> <!-- LIU KANG -->
      <action>maincpu.mw@003986A=6E5C</action>
      <action>maincpu.mw@003986C=4554</action>
      <action>maincpu.mw@003986E=2044</action>
      <action>maincpu.mw@0039870=414B</action>
      <action>maincpu.mw@0039872=4E48</action>
      <action>maincpu.mw@0039874=5327</action>
      <action>maincpu.mw@0039876=5320</action>
      <action>maincpu.mw@0039878=4843</action>
      <action>maincpu.mw@003987A=4D45</action>
      <action>maincpu.mw@003987C=5345</action>
      <action>maincpu.mw@003987E=4920</action>
      <action>maincpu.mw@0039880=204E</action>
      <action>maincpu.mw@0039882=4854</action>
      <action>maincpu.mw@0039884=5C45</action>
      <action>maincpu.mw@0039886=506E</action>
      <action>maincpu.mw@0039888=5341</action>
      <action>maincpu.mw@003988A=2E54</action>
      <action>maincpu.mw@003988C=4F20</action>
      <action>maincpu.mw@003988E=2046</action>
      <action>maincpu.mw@0039890=4C41</action>
      <action>maincpu.mw@0039892=204C</action>
      <action>maincpu.mw@0039894=4854</action>
      <action>maincpu.mw@0039896=2045</action>
      <action>maincpu.mw@0039898=5548</action>
      <action>maincpu.mw@003989A=414D</action>
      <action>maincpu.mw@003989C=534E</action>
      <action>maincpu.mw@003989E=6E5C</action>
      <action>maincpu.mw@00398A0=414B</action>
      <action>maincpu.mw@00398A2=474E</action>
      <action>maincpu.mw@00398A4=5020</action>
      <action>maincpu.mw@00398A6=534F</action>
      <action>maincpu.mw@00398A8=5345</action>
      <action>maincpu.mw@00398AA=5420</action>
      <action>maincpu.mw@00398AC=4548</action>
      <action>maincpu.mw@00398AE=4720</action>
      <action>maincpu.mw@00398B0=4552</action>
      <action>maincpu.mw@00398B2=5441</action>
      <action>maincpu.mw@00398B4=5345</action>
      <action>maincpu.mw@00398B6=5C54</action>
      <action>maincpu.mw@00398B8=546E</action>
      <action>maincpu.mw@00398BA=5248</action>
      <action>maincpu.mw@00398BC=4145</action>
      <action>maincpu.mw@00398BE=2054</action>
      <action>maincpu.mw@00398C0=4F54</action>
      <action>maincpu.mw@00398C2=5320</action>
      <action>maincpu.mw@00398C4=4148</action>
      <action>maincpu.mw@00398C6=204F</action>
      <action>maincpu.mw@00398C8=414B</action>
      <action>maincpu.mw@00398CA=4E48</action>
      <action>maincpu.mw@00398CC=5327</action>
      <action>maincpu.mw@00398CE=6E5C</action>
      <action>maincpu.mw@00398D0=5552</action>
      <action>maincpu.mw@00398D2=454C</action>
      <action>maincpu.mw@00398D4=202E</action>
      <action>maincpu.mw@0038498=6180</action> <!-- SMOKE AND HIDDEN -->
      <action>maincpu.mw@003849A=FFE0</action>
      <action>maincpu.mw@00384A4=6000</action>
      <action>maincpu.mw@00384A6=FFE0</action>
      <action>maincpu.mw@00384B0=6080</action>
      <action>maincpu.mw@00384B2=FFE0</action>
      <action>maincpu.mw@00384B4=6100</action>
      <action>maincpu.mw@00384B6=FFE0</action>
      <action>maincpu.mw@00384B8=6180</action>
      <action>maincpu.mw@00384BA=FFE0</action>
      <action>maincpu.mw@00C0C00=202D</action>
      <action>maincpu.mw@00C0C02=494D</action>
      <action>maincpu.mw@00C0C04=454C</action>
      <action>maincpu.mw@00C0C06=4E45</action>
      <action>maincpu.mw@00C0C08=2041</action>
      <action>maincpu.mw@00C0C0A=202D</action>
      <action>maincpu.mw@00C0C0C=FF00</action>
      <action>maincpu.mw@00C0C10=202D</action>
      <action>maincpu.mw@00C0C12=5245</action>
      <action>maincpu.mw@00C0C14=414D</action>
      <action>maincpu.mw@00C0C16=2043</action>
      <action>maincpu.mw@00C0C18=002D</action>
      <action>maincpu.mw@00C0C20=202D</action>
      <action>maincpu.mw@00C0C22=5553</action>
      <action>maincpu.mw@00C0C24=2042</action>
      <action>maincpu.mw@00C0C26=455A</action>
      <action>maincpu.mw@00C0C28=4F52</action>
      <action>maincpu.mw@00C0C2A=2D20</action>
      <action>maincpu.mw@00C0C2C=FF00</action>
      <action>maincpu.mw@00C0C30=202D</action>
      <action>maincpu.mw@00C0C32=4D53</action>
      <action>maincpu.mw@00C0C34=4B4F</action>
      <action>maincpu.mw@00C0C36=2045</action>
      <action>maincpu.mw@00C0C38=002D</action>
    </script>
    <script state="off">
      <action>maincpu.mw@0037B9C=0147</action> <!-- Display the regular four -->
      <action>maincpu.mw@0037B9E= B07</action>
      <action>maincpu.mw@0037BA0=0060</action>
    </script>
  </cheat>

  <cheat desc="No Friendship/Babality Restrictions">
    <script state="run">
      <action>maincpu.pb@1062490=00</action>
      <action>maincpu.pb@1062498=00</action>
      <action>maincpu.pb@10624A0=00</action>
      <action>maincpu.pb@10624A8=00</action>
    </script>
  </cheat>

  <cheat desc="Animality Doesn't Need Mercy">
    <script state="run">
      <action>maincpu.pb@1062B10=01</action>
    </script>
    <script state="off">
      <action>maincpu.pb@1062B10=00</action>
    </script>
  </cheat>
  
</mamecheat>

```