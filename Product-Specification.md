#Product Specification

##About the spec
This spec is a description of what the final product should look like.  It's basically the list of what the customer (NCSSAR) needs.

As with any contract product development process, the spec is an evolving, living document.  The customer defines the spec initially, and may need to revise it over time if more requirements come to light that could not be known at the outset.  The developer(s) may also want to propose modifications to the spec in order to make a more achievable goal.

The spec can be intentionally vague, leaving a lot of freedom for the developer, or, it can be highly specific.  In general, the developer has to meet the wording of the spec, so any part of the spec that is vague can be developed in whatever manner the developer chooses.

HOWEVER: Note that there is an extremely high bar for the decision to start using any computerized T-card system, as spelled out in the README.md file.  In other words, _the project lead is a control freak_, largely out of necessity, but at least partially due to personality...  Developers should stay in close contact with the project lead(s) regarding implementation plans, thoughts about what platform(s) to use, etc, before investing much time in any direction: important points about these decisions probably haven't been thought of before and won't come to light until the developer brings them up with the project lead(s).

Separately, the project lead is not the one to ultimately decide whether this system will work for the entire SAR team. The actual 'customer' in this scenario is the SAR leadership and the incident command team as a whole, which will bring many more considerations in to play. The project lead is on the incident command team and can try to predict many of the team's requirements, but, does not have the final say.

##Product Specification / Statement of Work
This spec is broken into three parts: 'requirements', 'nice-to-haves', and 'ideas'.  All items should begin in 'ideas'.  If the items in the 'ideas' section get fleshed out and agreed upon to a sufficient level of detail, they can get promoted to 'requirements' or 'nice-to-haves' as appropriate.

##Requirements
- **sign-in interface:** fast electronic sign-in at the logistics table (by whatever means) is the entry point for this whole process
- **networked:** server/client configuration on a local wifi network, without internet access
- **real-time updating:** new sign-ins from any node should be visible to all other nodes 'instantly'
- **cross-platform:** Windows server; Windows, iOS, Android clients
- **robust:** double-redundant or better real-time automatic backups both digitally and on paper (to networked printer); also fault-tolerant enough to allow the system to keep working - on paper if needed - if any or all parts of the system fail for any duration


##Nice-to-haves



##Ideas
- **xml-based T-card file format (.tml?):** one file for each human - each county keeps updated .tml's ready to go for mutual aid - privacy factors in here somehow
- **categorization:** accommodate the various T-card data fields and figure out how to display and group them appropriately
- **touch-screen interface:** ops could build teams on a large touch-screen inside the trailer, with an interface that looks and behaves like a T-card sleeve (and updates are instantly visible on all other nodes)
- **automatic printing of names, callsign, etc on assignment forms:** does sarsoft already provide for this in any way?  If not, can the sarsoft-generated assignment form PDF be a fillable form that this program can automatically fill out and print?