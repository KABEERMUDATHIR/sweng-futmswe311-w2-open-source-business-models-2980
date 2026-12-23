# Business Model Blueprint: Campus Transit

## 1. Project Overview

Campus Transit is an open-source campus shuttle tracking system designed for Nigerian universities. It consists of an API and a mobile client that help students locate university shuttle buses, check routes, and receive transport updates.

The project aims to improve campus transportation through accessible technology while building a community where developers, students, and universities can contribute to its development.

## 2. Target Market

The primary customers and users are:

- **Universities:** Institutions that need better management and monitoring of campus transportation.
- **Students:** Users who need reliable information about shuttle locations and routes.
- **Shuttle drivers:** Operators who need tools to communicate their location and service status.
- **Transport administrators:** Staff responsible for managing vehicles, routes, and transport operations.

The solution should consider the realities of Nigerian universities, including limited budgets, varying internet connectivity, mobile data costs, power interruptions, and the need for affordable Android devices.

## 3. Monetisation Strategy One: Open-Core Model

### Description

The Open-Core model makes the essential Campus Transit software freely available as open-source software while offering additional advanced features as paid services.

The community can access, study, modify, and contribute to the core software. Universities that need additional enterprise capabilities can pay for them.

### Free Features

- Basic shuttle location tracking.
- Route and stop information.
- Student-facing mobile application.
- Basic transport updates.
- Community support and documentation.

### Paid Features

- Advanced transport analytics and reporting.
- Dedicated university administration dashboard.
- Integration with existing university systems.
- Advanced access controls.
- Priority technical support.
- Service-level agreements and enterprise assistance.

### Advantages

- Encourages developers and universities to adopt the project.
- Builds a community around the open-source core.
- Creates revenue from institutions that need advanced services.
- Allows universities to start with the free version before purchasing additional features.

### Disadvantages

- Requires a clear distinction between free and paid features.
- Some community members may feel excluded if important functionality is restricted.
- Developing and maintaining separate paid features requires additional resources.

## 4. Monetisation Strategy Two: Managed SaaS Model

### Description

Under the Managed Software as a Service (SaaS) model, the project team hosts and manages Campus Transit on behalf of universities.

Instead of installing and maintaining the entire system themselves, universities pay a subscription or service fee to use the hosted platform.

### Possible Revenue Sources

- Annual university subscription plans.
- Monthly or annual hosting fees.
- Charges based on the number of active vehicles or campuses.
- Paid onboarding and system configuration.
- Training and technical support.

### Advantages

- Universities do not need to manage their own servers.
- The project team can manage updates, backups, and maintenance.
- Provides recurring revenue.
- Makes deployment easier for institutions with limited technical staff.

### Disadvantages

- Hosting and maintenance create continuous operating costs.
- Poor internet connectivity can affect access to the service.
- Universities may have concerns about storing student and transport data on an external platform.
- The project team must provide reliable support and protect hosted information.

## 5. Comparison of the Two Strategies

| Evaluation Area | Open-Core | Managed SaaS |
|---|---|---|
| Main revenue source | Paid advanced features and support | Subscription and hosting fees |
| University responsibility | May manage its own installation | Project team manages hosting |
| Initial adoption | Free core encourages adoption | Subscription may create an entry barrier |
| Maintenance | Shared between community and institution | Mainly handled by project team |
| Revenue pattern | Depends on paid features and services | Recurring subscriptions |
| Main challenge | Balancing free and paid features | Hosting costs and service reliability |

## 6. Recommended Business Model

The recommended approach is a **hybrid model combining Open-Core and Managed SaaS**.

The essential Campus Transit API and mobile client should remain open source. Universities should be able to deploy and operate the core system themselves without being forced to purchase a subscription.

For institutions that prefer convenience, the project team can offer a managed hosting service with additional administration tools, analytics, backups, technical support, and service-level agreements.

This approach is suitable for Nigerian universities because institutions have different budgets and technical capabilities.

For example:

- A university with its own ICT department can deploy and manage the open-source version.
- A university with limited technical staff can subscribe to the managed service.
- A university that needs additional reporting and administrative features can purchase optional enterprise services.

Pricing should be flexible and transparent, with options for annual institutional payments and affordable plans based on the size of the deployment.

## 7. Intellectual Property Protection

The project should protect its intellectual property while preserving the freedoms associated with open-source software.

The following measures are recommended:

1. **Choose a recognised open-source licence:** Publish the core software under a clearly identified licence so users understand their rights and obligations.
2. **Protect project branding:** Retain control of the Campus Transit name and logo through appropriate trademark and branding policies.
3. **Define contribution ownership:** Clearly explain the rights contributors grant when submitting code. If dual licensing is considered, obtain appropriate contributor permission before relying on contributions for commercial relicensing.
4. **Protect private information:** Never publish API keys, passwords, private credentials, or confidential university data in the repository.
5. **Document commercial services:** Clearly distinguish the open-source core from optional paid services.

One possible licensing approach is the GNU Affero General Public License (AGPL) for the core software, alongside a separate commercial licence for customers who require different licensing terms. This arrangement requires careful legal and contribution-policy planning before implementation.

## 8. Building Community Trust

The success of an open-source project depends on trust and participation. The project should:

- Keep the core software genuinely open and usable.
- Publish clear contribution guidelines.
- Maintain a public roadmap and development discussions.
- Review community contributions fairly.
- Explain which features are free and which services are paid.
- Avoid using paid services to create unnecessary restrictions on the open-source core.
- Provide documentation that allows universities to deploy the software independently.
- Handle security reports responsibly.
- Respect user privacy and protect student and transport information.

These practices help contributors and universities understand how the project is managed and how revenue supports its sustainability.

## 9. Nigerian Market Considerations

The business model should account for local operating conditions.

- **Affordability:** Offer pricing that considers different university budgets.
- **Connectivity:** Design the mobile client to use data efficiently and handle unreliable internet connections.
- **Infrastructure:** Consider power interruptions and the cost of maintaining reliable hosting.
- **Local support:** Provide documentation, onboarding, and technical support suited to university ICT teams.
- **Data protection:** Handle personal and transport-related information responsibly and consider applicable Nigerian data protection requirements.
- **Flexible deployment:** Support self-hosting for institutions that prefer to manage their own infrastructure.

## 10. Conclusion

A hybrid Open-Core and Managed SaaS model provides a practical path to sustainability for Campus Transit.

Keeping the core software open encourages adoption, transparency, and community contributions. Offering optional managed hosting, enterprise features, training, and technical support creates revenue that can fund continued development and maintenance.

By balancing commercial sustainability with open-source principles, Campus Transit can serve universities with different budgets and technical capabilities while maintaining community trust.