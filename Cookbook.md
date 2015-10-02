TODO

##Example #1: Traditonal pattern
    <PatternsFile>
      <Type name="demo pattern">
        <Repeat amount="36" angle="10">
          <Pattern bullet="basic bullet" velocity="10" angle_change="1" cooldown="20" duration="100"/>
        </Repeat>
      </Type>
    </PatternsFile>

##Example #2: Cute flower pattern
    <PatternsFile>
      <Type name="demo pattern">
        <Repeat amount="36" angle="10">
          <Pattern bullet="basic bullet" velocity="10" angle_change="5" cooldown="5" duration="150" aim_player="yes" offset_x="-100" offset_y="150"/>
        </Repeat>
      </Type>
    </PatternsFile>