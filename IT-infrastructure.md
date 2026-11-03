> 🌐 **English** · [Français](FR-Infrastructure-IT)

# 💻 7. IT infrastructure

| At a glance | |
|---|---|
| **Where** | IT infrastructure > Assets, Access register, Incidents |
| **Who** | All roles request; IT managers and managers approve and manage |
| **Key permissions** | View assets; manage assets; request and approve equipment movement; view access register; manage incidents |

## 7.1 The asset register

<div align="justify">

The **asset register** lists the organization's equipment: laptops, phones, servers, network devices, storage devices and peripherals. Each asset has a tag, a name, a type, a status, a condition, a location and, when it is in use, a holder. Warranty dates are tracked so that expiring warranties show up in reports.

</div>

| Status | Meaning |
|---|---|
| In stock | Available in the store. |
| Assigned | Given to a person. |
| In repair | Being repaired. |
| Off site | Outside the premises (for example approved for a field mission). |
| Lost / Stolen | Reported missing; this should also be reported as an incident. |
| Retired | No longer in use; kept for the record. |

| Condition | Meaning |
|---|---|
| New | Unused. |
| Good | Works well. |
| Fair | Works with minor wear. |
| Poor | Needs attention soon. |
| Damaged | Not fit for normal use. |

### Registering, assigning and returning

1. Open **IT infrastructure > Assets > Asset register** and select **New asset**.
2. Fill in the tag, name, type, manufacturer, model, serial number, location, and the purchase and warranty details, then save.
3. To give the asset to someone, assign it to that person; to take it back, return it to stock. Each step is added to the asset's history.

## 7.2 Equipment movements

<div align="justify">

Equipment that leaves the premises must be approved and tracked. Anyone with the request permission can ask; an authorised approver decides.

</div>

1. Open **IT infrastructure > Assets > Equipment movements** and select **New request**.
2. Choose the equipment, then state the purpose, the destination, the departure date and the expected return date.
3. The request goes to an approver (**Awaiting approval**). When approved, the asset is **Out of the premises**.
4. When the equipment comes back, mark it **Returned**. Items not returned by the expected date are flagged as overdue on dashboards and in the executive report.

| Movement status | Meaning |
|---|---|
| Awaiting approval | Requested and waiting for a decision. |
| Approved | Allowed to leave. |
| Rejected | Not allowed. |
| Out of the premises | The equipment is outside. |
| Returned | Back on the premises. |
| Cancelled | Withdrawn. |

## 7.3 Access register

<div align="justify">

The **access register** records who has access to which system or resource, for example e-mail, file storage, accounting, VPN, HR system or the network, and at which level (*read only*, *read and write*, *administrator*). Reviewing it regularly shows access that should be removed when someone changes role or leaves. Your organization adds its own systems under **Administration > System > Lookup tables**.

</div>

## 7.4 Incidents

<div align="justify">

Report anything that threatens information or operations: a lost laptop, a suspicious e-mail, a service outage. Open **IT infrastructure > Incidents**, describe what happened and choose the **severity** (*Low, Medium, High, Critical*). The incident becomes a case, so the team is notified and the history is kept. Incident details are visible only to the people who handle incidents.

</div>

> [!IMPORTANT]
> **Important**
> Report a lost or stolen device immediately, even if you are not sure. Speed limits the damage.

---
← [Controlled files](Controlled-files)  |  [Home](Home)  |  [Archive and records](Archive-and-records) →
