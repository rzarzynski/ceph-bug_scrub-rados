*Goal*
Add an optional preferred-site mode for stretch clusters so users can choose which site should survive a network split, while still allowing the other site to take over if the preferred site is no longer healthy enough.

*Problem Statement*
Today, stretch mode uses the connectivity election strategy. During a split between the two data sites, the side with the better connectivity score wins.

Users currently have no supported way to define one site as preferred. User might prefer a site over another due to primary/secondary deployment or they simply have applications running only in the primary site and not in the secondary.
Some users prefer one site more than the other granted they are both somewhat healthy during network partition.
This would support preferred/secondary-site deployments while preserving automatic failover.

*Scope*
Add an optional preferred-site mode for stretch clusters.

Keep the existing connectivity-score behavior as the default mode.

In preferred mode, prefer the configured site when it is sufficiently healthy.

Site health should consider:

A minimum percentage of the site being available, initially targeting around 70%.

Enough MONs are available to form a valid quorum.

Enough OSD/data availability exists to safely continue operation.

If the preferred site does not meet the health requirements, allow the other site to take over.

Do not rely on MON rank or small connectivity-score differences to determine preference.

*Not in Scope*
Supporting preferred more in 3 AZ or more sites.

*Dependencies*
Cluster must be in Stretch Mode.

*Users*
This is intended for users running stretch mode who need deterministic site preference during a network partition.

*Typical use cases include:*

primary/secondary data-center deployments.
