This page describes all aspects related to the specification of new features for the imeji software developed by the MPDL.

# Team
The imeji specifications are done by MPDL service manager:
* Inga: https://outbox.mpdl.mpg.de
* Natasa: http://imeji.org
* Kristina: http://edmond.mpdl.mpg.de/imeji/
* Lu: http://mpdlcam.mpdl.mpg.de/
* Markus: https://gluons.mpdl.mpg.de

... together with MPDL imeji developers!

# Meetings
### Weekly
* The service manager team meets every **Wednesday from 11:30 to 12:30** (timeboxed) in room 204
* **Topics are managed in a backlog** in room 204
 * If backlog is empty, meeting is cancelled 

### Release Planning
* The release planning happens **before the begin of a new release**
* Only the next release is defined
* Only features with complete specification are eligible for a release

# Features management 
* Features are managed in a Kanban **Backlog in room 204**
* Only members of the service manager team can add features to the backlog
* The backlog contains the following columns:
 1. _New_: Features still not introduced to the service manager team
 2. _Todo_: All features not already specified, odered by value and priority
 3. _Specs_: Features being specified (**Max 2 Features** at once)
 4. _Ready_: Features with enough specification (agreed by service managers and devevlopers) (**Max 5 features** at once)
* Features specifications are documented in Github issues: https://github.com/MPDL-Innovations/spot/issues

# Process
1. A new Feature is added by a service manager to the backlog _New_ column 
2. The feature is presented to the whole team during the next _Weekly_
3. The feature is ordered in _Todo_
4. If the _Specs_ contains less than 2 features, the first ranked feature in _Todo_ is moved to _Specs_
5. One or many service managers get responsible for this feature and:
 1. Create a new Github issue for this feature with the tag _New Feature_
 2. Ask all related person for input (developers, users, etc.)
 3. Prepare a first version of the specifications 
 4. Present the first version during the _Weekly_
 5. If necessary, rework the specs for the next _Weekly_
 6. Enter the finalized specifications into the related Github issue description
6. If the issue is specified and there are less than 5 issues in _Ready_, the issue is moved to _Ready_
7. QA team is informed about new issues in _Ready_ by MPDL imeji developers
8. By release planning, the service manager team decides if the feature is added to the next release 

