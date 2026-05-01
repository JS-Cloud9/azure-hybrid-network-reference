Problem statement — What design problem is this solving?
Constraints and assumptions — What did you assume about scale, regulatory environment, identity, etc.?
Topology choice — Hub-and-spoke vs Azure Virtual WAN vs flat VNet, with reasoning
IP addressing — RFC 1918 ranges chosen, why, how this avoids overlap with typical on-prem
Routing — UDRs, BGP propagation behavior, default route handling
Security zones — Where inspection happens, what's allowed where, segmentation model
AKS networking deep-dive — kubenet vs Azure CNI vs CNI Overlay tradeoffs, with your recommendation and why
DNS — Private DNS zones, conditional forwarding from on-prem, AKS DNS integration
