# Sc-element types
> TODO: Describe types there

> TODO: Types compare during search

<table>
  <tr>
    <th>Graphical (SCg)</th>
    <th>C</th>
    <th>C++</th>
  </tr>

  <tr>
    <td><img src="images/scg/scg_node.png"></img></td>
    <td>sc_type_node</td>
    <td>ScType::NODE</td>
  </tr>

  <tr>
    <td><img src="images/scg/scg_node_const.png"></img></td>
    <td>sc_type_node | sc_type_const</td>
    <td>ScType::NODE_CONST</td>
  </tr>

  <tr>
    <td><img src="images/scg/scg_node_var.png"></img></td>
    <td>sc_type_node | sc_type_var</td>
    <td>ScType::NODE_VAR</td>
  </tr>

  <tr>
    <td><img src="images/scg/scg_node_const_tuple.png"></img></td>
    <td>sc_type_node | sc_type_const | sc_type_node_tuple</td>
    <td>ScType::NODE_CONST_TUPLE</td>
  </tr>

  <tr>
    <td><img src="images/scg/scg_node_var_tuple.png"></img></td>
    <td>sc_type_node | sc_type_var | sc_type_node_tuple</td>
    <td>ScType::NODE_VAR_TUPLE</td>
  </tr>

  <tr>
    <td><img src="images/scg/scg_node_const_struct.png"></img></td>
    <td>sc_type_node | sc_type_const | sc_type_node_struct</td>
    <td>ScType::NODE_CONST_STRUCT</td>
  </tr>

  <tr>
    <td><img src="images/scg/scg_node_var_struct.png"></img></td>
    <td>sc_type_node | sc_type_var | sc_type_node_struct</td>
    <td>ScType::NODE_VAR_STRUCT</td>
  </tr>

  <tr>
    <td><img src="images/scg/scg_node_const_role.png"></img></td>
    <td>sc_type_node | sc_type_const | sc_type_node_role</td>
    <td>ScType::NODE_CONST_ROLE</td>
  </tr>

  <tr>
    <td><img src="images/scg/scg_node_var_role.png"></img></td>
    <td>sc_type_node | sc_type_var | sc_type_node_role</td>
    <td>ScType::NODE_VAR_ROLE</td>
  </tr>

  <tr>
    <td><img src="images/scg/scg_node_const_norole.png"></img></td>
    <td>sc_type_node | sc_type_const | sc_type_node_norole</td>
    <td>ScType::NODE_CONST_NOROLE</td>
  </tr>

  <tr>
    <td><img src="images/scg/scg_node_var_norole.png"></img></td>
    <td>sc_type_node | sc_type_var | sc_type_node_norole</td>
    <td>ScType::NODE_VAR_NOROLE</td>
  </tr>

  <tr>
    <td><img src="images/scg/scg_node_const_class.png"></img></td>
    <td>sc_type_node | sc_type_const | sc_type_node_class</td>
    <td>ScType::NODE_CONST_CLASS</td>
  </tr>

  <tr>
    <td><img src="images/scg/scg_node_var_class.png"></img></td>
    <td>sc_type_node | sc_type_var | sc_type_node_class</td>
    <td>ScType::NODE_VAR_CLASS</td>
  </tr>

  <tr>
    <td><img src="images/scg/scg_node_const_abstract.png"></img></td>
    <td>sc_type_node | sc_type_const | sc_type_node_abstract</td>
    <td>ScType::NODE_CONST_ABSTRACT</td>
  </tr>

  <tr>
    <td><img src="images/scg/scg_node_var_abstract.png"></img></td>
    <td>sc_type_node | sc_type_var | sc_type_node_abstract</td>
    <td>ScType::NODE_VAR_ABSTRACT</td>
  </tr>

  <tr>
    <td><img src="images/scg/scg_node_const_material.png"></img></td>
    <td>sc_type_node | sc_type_const | sc_type_node_material</td>
    <td>ScType::NODE_CONST_MATERIAL</td>
  </tr>

  <tr>
    <td><img src="images/scg/scg_node_var_material.png"></img></td>
    <td>sc_type_node | sc_type_var | sc_type_node_material</td>
    <td>ScType::NODE_VAR_MATERIAL</td>
  </tr>

  <tr>
    <td><img src="images/scg/scg_edge_common.png"></img></td>
    <td>sc_type_edge_common</td>
    <td>ScType::EDGE_UCOMMON</td>
  </tr>

  <tr>
    <td><img src="images/scg/scg_edge_common_orient.png"></img></td>
    <td>sc_type_arc_common</td>
    <td>ScType::EDGE_DCOMMON</td>
  </tr>

  <tr>
    <td><img src="images/scg/scg_edge_const_common.png"></img></td>
    <td>sc_type_edge_common | sc_type_const</td>
    <td>ScType::EDGE_UCOMMON_CONST</td>
  </tr>

  <tr>
    <td><img src="images/scg/scg_edge_var_common.png"></img></td>
    <td>sc_type_edge_common | sc_type_var</td>
    <td>ScType::EDGE_UCOMMON_VAR</td>
  </tr>

  <tr>
    <td><img src="images/scg/scg_edge_const_common_orient.png"></img></td>
    <td>sc_type_arc_common | sc_type_const</td>
    <td>ScType::EDGE_DCOMMON_CONST</td>
  </tr>

  <tr>
    <td><img src="images/scg/scg_edge_var_common_orient.png"></img></td>
    <td>sc_type_arc_common | sc_type_var</td>
    <td>ScType::EDGE_DCOMMON_VAR</td>
  </tr>

  <tr>
    <td><img src="images/scg/scg_edge_access.png"></img></td>
    <td>sc_type_arc_access</td>
    <td>ScType::EDGE_ACESS</td>
  </tr>

  <tr>
    <td><img src="images/scg/scg_edge_const_pos_perm.png"></img></td>
    <td>sc_type_arc_access | sc_type_const | sc_type_arc_pos | sc_type_arc_perm</td>
    <td>ScType::EDGE_ACCESS_CONST_POS_PERM</td>
  </tr>

  <tr>
    <td><img src="images/scg/scg_edge_var_pos_perm.png"></img></td>
    <td>sc_type_arc_access | sc_type_var | sc_type_arc_pos | sc_type_arc_perm</td>
    <td>ScType::EDGE_ACCESS_VAR_POS_PERM</td>
  </tr>

  <tr>
    <td><img src="images/scg/scg_edge_const_neg_perm.png"></img></td>
    <td>sc_type_arc_access | sc_type_const | sc_type_arc_neg | sc_type_arc_perm</td>
    <td>ScType::EDGE_ACCESS_CONST_NEG_PERM</td>
  </tr>

  <tr>
    <td><img src="images/scg/scg_edge_var_neg_perm.png"></img></td>
    <td>sc_type_arc_access | sc_type_var | sc_type_arc_neg | sc_type_arc_perm</td>
    <td>ScType::EDGE_ACCESS_VAR_NEG_PERM</td>
  </tr>

  <tr>
    <td><img src="images/scg/scg_edge_const_fuz_perm.png"></img></td>
    <td>sc_type_arc_access | sc_type_const | sc_type_arc_fuz | sc_type_arc_perm</td>
    <td>ScType::EDGE_ACCESS_CONST_FUZ_PERM</td>
  </tr>

  <tr>
    <td><img src="images/scg/scg_edge_var_fuz_perm.png"></img></td>
    <td>sc_type_arc_access | sc_type_var | sc_type_arc_fuz | sc_type_arc_perm</td>
    <td>ScType::EDGE_ACCESS_VAR_FUZ_PERM</td>
  </tr>

  <tr>
    <td><img src="images/scg/scg_edge_const_pos_temp.png"></img></td>
    <td>sc_type_arc_access | sc_type_const | sc_type_arc_pos | sc_type_arc_temp</td>
    <td>ScType::EDGE_ACCESS_CONST_POS_TEMP</td>
  </tr>

  <tr>
    <td><img src="images/scg/scg_edge_var_pos_temp.png"></img></td>
    <td>sc_type_arc_access | sc_type_var | sc_type_arc_pos | sc_type_arc_temp</td>
    <td>ScType::EDGE_ACCESS_VAR_POS_PERM</td>
  </tr>

  <tr>
    <td><img src="images/scg/scg_edge_const_neg_temp.png"></img></td>
    <td>sc_type_arc_access | sc_type_const | sc_type_arc_neg | sc_type_arc_temp</td>
    <td>ScType::EDGE_ACCESS_CONST_NEG_TEMP</td>
  </tr>

  <tr>
    <td><img src="images/scg/scg_edge_var_neg_temp.png"></img></td>
    <td>sc_type_arc_access | sc_type_var | sc_type_arc_neg | sc_type_arc_temp</td>
    <td>ScType::EDGE_ACCESS_VAR_NEG_PERM</td>
  </tr>

  <tr>
    <td><img src="images/scg/scg_edge_const_fuz_temp.png"></img></td>
    <td>sc_type_arc_access | sc_type_const | sc_type_arc_fuz | sc_type_arc_temp</td>
    <td>ScType::EDGE_ACCESS_CONST_FUZ_TEMP</td>
  </tr>

  <tr>
    <td><img src="images/scg/scg_edge_var_fuz_temp.png"></img></td>
    <td>sc_type_arc_access | sc_type_var | sc_type_arc_fuz | sc_type_arc_temp</td>
    <td>ScType::EDGE_ACCESS_VAR_FUZ_PERM</td>
  </tr>

</table>
