# What is ndfc-roles?

ndfc-roles is a set of Ansible roles that facilitate creation and maintenance of VXLAN/EVPN fabrics using Cisco's Network Dashboard Fabric Controller (NDFC).  Example playbooks are included that leverage the roles to perform various tasks, such as create a fabric, add devices, create networks and vrfs, etc. 

# How do I get started?

First, you'll need a Nexus Dashboard (formerly DCNM) controller.  With that installed, you'll click on the Services tab and, under the Actions menu, select "Upload Service."  In the popup, you'll click on the link where it says "Go to the [CISCO DC App Center](https://dcappcenter.cisco.com/) to view and download more services".  In the DC App Center, search for "Fabric Controller" and download the app named Nexus Dashboard Fabric Controller.  You can save it locally, or to an http server (it's about 2GB).  Once saved, go back to the Upload Service and select Remote (if saved to an http server) or Local (if saved to your local host).  When the app is installed, click on Open.  If the app launches, you're ready to use ndfc-roles to create VXLAN/EVPN fabrics using Ansible.
