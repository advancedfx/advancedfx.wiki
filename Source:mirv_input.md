# Subcommands

## <tt>mirv_input camera</tt>

Enables the camera input mode.

* Overrides the game's camera
* The camera mode input is suspended as long as the console is open
* Camera mode overrides <tt>[[mirv_campath|Source:mirv_campath]]</tt>
* For sensitivity control see <tt>mirv_input cfg</tt> below

Currently the key / mouse bindings are hard-coded as follows:

* **End input mode**: [ESC]
* **Ignore and pass through next key**: [CTRL]
* **Reset view and speed**: [HOME],[NUMPAD 5]
* **Move forward**: [W],[NUMPAD 8], left mouse button [when mouseMoveSupport is enabled](#mirv_input-cfg)
* **Move backward**: [S], [NUMPAD 2], left mouse button [when mouseMoveSupport is enabled](#mirv_input-cfg)
* **Move left**: [A], [NUMPAD 4], left or right mouse button [when mouseMoveSupport is enabled](#mirv_input-cfg)
* **Move right**: [D], [NUMPAD 6], left or right mouse button [when mouseMoveSupport is enabled](#mirv_input-cfg)
* **Move up**: [R], [NUMPAD 9], right mouse button [when mouseMoveSupport is enabled](#mirv_input-cfg)
* **Move down**: [F], [NUMPAD 3], right mouse button [when mouseMoveSupport is enabled](#mirv_input-cfg)
* **Zoom in** (decrease FOV): [PAGE UP], [NUMPAD 7], mouse scroll up [when mouseMoveSupport is enabled](#mirv_input-cfg)
* **Zoom out** (increase FOV): [PAGE DOWN], [NUMPAD 1], mouse scroll down [when mouseMoveSupport is enabled](#mirv_input-cfg)
* **Roll left**: [Z], [NUMPAD 0]
* **Roll right**: [X], [NUMPAD . (decimal)]
* **Look down**: [DOWN ARROW], move mouse backward
* **Look up**: [UP ARROW], move mouse forward
* **Look left**: [LEFT ARROW], move mouse left
* **Look right**: [RIGHT ARROW], move mouse right
* **Increase overall speed** (double): <tt>+</tt>
* **Decrease overall speed** (half): <tt>-</tt>

* all keys not mentioned go through unmodified

### Third person camera:

For GOTV demos you should switch to free camera view and then execute:<br/>
<tt>mirv_input camera</tt>

For POV demos we recommend to execute the following commands:<br />
<tt>sv_cheats 1</tt><br />
<tt>thirdperson</tt><br />
<tt>mirv_input camera</tt>

## <tt>mirv_input cfg</tt>

Access to input mode configuration.

* **<tt>mirv_input cfg msens _&lt;dValue&gt;_</tt>** : Set mouse sensitivity to floating point value _&lt;dValue&gt;_
* **<tt>mirv_input cfg ksens _&lt;dValue&gt;_</tt>** : Set keyboard sensitivity to floating point value _&lt;dValue&gt;_
* **<tt>mirv_input cfg mouseMoveSupport _0|1_</tt>** : If enabled, use the mouse buttons to adjust the camera

Enter <tt>mirv_input cfg</tt> into the console for a full list of options.

## <tt>mirv_input end</tt>

Ends current input mode(s).

## `mirv_input order`

Allows to change order in which camera input of HLAE is applied.

# See also

* See also: [[Tutorial: Spectator smooth]]
* [[Source:Commands]]
* [[mirv_campath|Source:mirv_campath]]
* [[Source:Order of camera overrides]]