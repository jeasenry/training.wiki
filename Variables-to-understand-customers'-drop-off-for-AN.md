#### Applicant variables
 Variable|Details|Actionable|Data source|Proxy
:--------:|--------------------------|--------|--------|-------- 
 Fico||Low|AN|
 Galaxy ||Low|AN|
 Income ||Low|AN|
 Location ||Low|AN|
 Job title ||Low|AN|
 Joint/Single||Low|AN|
 Bank relationship||Low|AN|
 Card customer||Low|AN|
 DTI||Low|AN|
### Bureau variables
 
#### Deal Structure
 Variables |Details|Actionable|Data source|Proxy
:--------:|--------------------------|--------|--------|-------- 
APR|min,max, ptr, market APR|strong|AN, LS|
Stip|POI, VOE, Fraud, etc|strong|not available|need test, borrow info from dealer tests
Security quiz||strong|not available|need test
ATF| Compare to our policy |Strong|AN, LS|
term |Compare to our policy|Strong|AN,LS|
Monthly payment||Strong|AN, LS|
LTV ||Moderate|AN | Dropoff -estimate from VIN
Backend|warranty, Gap, insurance, etc|AN|Dropoff-not available
  
#### Vehicle Information
 Variables |Details|Actionable|Data source|Proxy
:--------:|--------------------------|--------|--------|-------- 
 Year |Compare to our policy|Strong|Config,AN, LS|
 Mileage|Compare to our policy|Strong|Config,AN, LS|
 Category||Moderate|Config,AN, LS|
 Electricity||Moderate|Config,AN, LS|
 Model||Moderate|Config,AN, LS|
 Make||Moderate|Config,AN, LS|
 Luxury||Moderate|Config,AN, LS|
 Sensing||Moderate|Config,AN, LS|
 Fuel efficiency||Moderate|Config,AN, LS|
 
Note: 
Approval-to-RIC -- use configuration data, after cashout -- final deal variables, drop-off -- use LS data
 
#### Clickstream data
 Variables |Details|Actionable|Data source|Proxy
:--------:|--------------------------|--------|--------|-------- 
# of visits||Low|Site Catalyst|
# of pages||Low|Site Catalyst|
# of pages per visit||Low|Site Catalyst|
# of specific pages| dealer location, detail, VIN, etc|Low|Site Catalyst|
whether visit specific pages| dealer location, detail, VIN, etc|Low|Site Catalyst|
ratio of specific pages||Low|Site Catalyst|
duration||Low|Site Catalyst|
time per page||Low|Site Catalyst|
max time of all pages||Low|Site Catalyst|
time|morning, noon, afternoon, evening|Low|Site Catalyst|
day|weekday, weekend|Low|Site Catalyst|
device|computer, mobile|Low|Site Catalyst|
operation|Windows,Mac, Android|Low|Site Catalyst|
path|sequence of pages|Low|Site Catalyst|

#### web design variables
 Variables |Details|Actionable|Data source|Proxy
:--------:|--------------------------|--------|--------|-------- 