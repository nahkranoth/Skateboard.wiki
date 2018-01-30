In Skateboard.cs > FixedUpdate; you can see I'm tracking:
ZOsciloscope.SetNormalizedValue (transform.eulerAngles.z / 360);

**Expected behaviour:**
By doing a "heelflip" (dragging from middle to right) it turns around it's Z axis. This should result in a Z axis going from 0 to 360; and non of the other axis moving.

By doing a "frontfoot impossible" (dragging from middle to top) it turns around it's X axis. This should result in a Z axis that stays on 0 and a X-axis going from 0 to 360.

**What actually happens:**
For both the tricks Z axis moves in a slightly different pattern; The X axis remains mostly steady around 0;

**What I think is happening:**
Although the transform.rotation says it's on 0,0,0; I have the feeling the skateboard is actually offsetted in rotation from the World-axis. Thus all the Axis's of the skateboard should be adjusted to it's orientation towards the World-axis. The problem is that all the skateboard's axis (local and normal) are giving a (0,0,0)
readout for some reason.