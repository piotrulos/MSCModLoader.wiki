# UnifiedRaycast Class


Unified Raycast, use this to get interaction raycast results



## Definition
**Namespace:** <a href="N_MSCLoader">MSCLoader</a>  
**Assembly:** MSCLoader (in MSCLoader.dll) Version: 1.4.0.388

**C#**
``` C#
public class UnifiedRaycast : MonoBehaviour
```



<a href="https://github.com/piotrulos/MSCModLoader/blob/master/MSCLoader/MSCLoader/CoreAssets/UnifiedRaycast.cs" title="View the source code">

View Source</a>

<table><tr><td><strong>Inheritance</strong></td><td>Object  →  Object  →  Component  →  Behaviour  →  MonoBehaviour  →  UnifiedRaycast</td></tr>
</table>



## Methods
<table>
<tr>
<td><a href="M_MSCLoader_UnifiedRaycast_GetHit">GetHit</a></td>
<td>Returns true if provided collider is hit as first element on all layers</td></tr>
<tr>
<td><a href="M_MSCLoader_UnifiedRaycast_GetHitAll">GetHitAll</a></td>
<td>Returns true if provided collider is hit (checks against all colliders that raycast hits)</td></tr>
<tr>
<td><a href="M_MSCLoader_UnifiedRaycast_GetHitInteraction">GetHitInteraction</a></td>
<td>Returns true if collider is hit only on "Tools", "HingedObjects", "Dashboard" layers</td></tr>
<tr>
<td><a href="M_MSCLoader_UnifiedRaycast_GetHitName">GetHitName</a></td>
<td>Returns name of the first raycast hit</td></tr>
<tr>
<td><a href="M_MSCLoader_UnifiedRaycast_GetHitNames">GetHitNames</a></td>
<td>Returns names of all raycast hits</td></tr>
<tr>
<td><a href="M_MSCLoader_UnifiedRaycast_GetRaycastHit">GetRaycastHit</a></td>
<td>Returns RaycastHit so you can parse it yourself</td></tr>
<tr>
<td><a href="M_MSCLoader_UnifiedRaycast_GetRaycastHitInteraction">GetRaycastHitInteraction</a></td>
<td>Returns RaycastHit from interaction layers so you can parse it yourself</td></tr>
<tr>
<td><a href="M_MSCLoader_UnifiedRaycast_GetRaycastHits">GetRaycastHits</a></td>
<td>Returns RaycastHit[] so you can parse it yourself</td></tr>
</table>

## See Also


#### Reference
<a href="N_MSCLoader">MSCLoader Namespace</a>  
