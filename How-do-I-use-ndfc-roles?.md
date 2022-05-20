# The main playbooks

These create the two fabrics and the MSD fabric and are located in the top-level directory:

Ref | Playbook | Description
--- | -------- | -----------
1 | ``example_ndfc_rest_fabric_create_f1.yml`` | creates VXLAN/EVPN fabric f1 without connectivity to an MSD fabric
2 | ``example_ndfc_rest_fabric_create_f2.yml`` | creates VXLAN/EVPN fabric f2 without connectivity to an MSD fabric
3 | ``example_ndfc_rest_fabric_create_msd_with_children.yml`` | creates VXLAN/EVPN fabrics f1 and f2, connecting them through an MSD fabric

Hence, you should use either (1 and 2) OR 3 (which creates 1 and 2, but with MSD connectivity).  That is, (1 and 2) are mutually exclusive to 3.

# Inventory

The main playbooks read an inventory located in **[ndfc_common](https://github.com/allenrobel/ndfc-roles/blob/master/roles/ndfc_common)**.  You'll want to edit this to match the number of leafs, spines, and border gateways in your topology.  You'll also change various details of the configuration to suit your requirements here.  See **[ndfc_common/README.md](https://github.com/allenrobel/ndfc-roles/blob/master/roles/ndfc_common/README.md)**. for details.

# Roles used by the main playbooks

```bash
ndfc_rest_config_deploy_all
ndfc_device_merged
ndfc_rest_fabric_create
ndfc_network_replaced_all
ndfc_policy_vrf_rt_import_loop
ndfc_rest_vpc_create
ndfc_vpc_interface_merged_all
```

And, in the case of MSD, the following additional Roles are used:

```bash
ndfc_rest_fabric_msd_create
msdc_rest_fabric_msd_child_add
```

# What are the other roles for?

The remaining Roles are provided as examples which facilitate various day2 ops.

