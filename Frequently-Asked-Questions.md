### How did you obtain these records?
Through the power of **\#FOIA** (or in this case, "WVFOIA", specifically [W.Va. Code § 29B-1-1 et. seq.](https://code.wvlegislature.gov/29B-1-1/)). See the [Data Sources](https://wv-gov-flights.pages.dev/data-sources) page for more information and the records as they were released from the respective public bodies.

### Does this include all aircraft used or owned by West Virginia government(s)?
No. This data currently only includes trips on aircraft owned & operated by the [West Virginia State Aviation Division](https://aviation.wv.gov). This includes usage by the West Virginia State Police, West Virginia Attorney General's Office, and more, but does not include aircraft owned & operated by the US Government or the West Virginia National Guard (however WVNG executives have used state aircraft in just a few instances, [\[source\]](https://wv-gov-flights.pages.dev/trips?search=guard)).

Additionally other entities, like West Virginia University (see [wvu-flights](https://github.com/AustinDizzy/wvu-flights)), may contract to private travel service providers instead of using services offered by the State.

### Who pays for these flights?
The "Invoiced Amount" displayed on each trip is invoiced to the requestor of the flight (ie. the State office or department) who ultimately pays for it with agency funds (ie. public monies).

### Does the Invoiced Amount shown include all associated costs with flying the State-owned aircraft for the trip?
No. Certain costs like fuel, pilot time & expenses, passenger requests like catering, required aircraft maintenance, and administrative costs are currently not included in this dataset. The [WV Checkbook](https://www.wvcheckbook.gov) can be used to browse the WV Department of Administration's State Aviation Division expenses.

### I noticed something wrong, experienced a bug, or otherwise have a question about the site or data.
Open an issue via [GitHub Issues](https://github.com/AustinDizzy/wvu-flights/issues) or send an email to the mailing list at [~abs/wv-gov-flights@lists.sr.ht](mailto:~abs/wv-gov-flights@lists.sr.ht).

### Are all these flights a waste of taxpayer money?
Not necessarily. State-owned aircraft can be efficient when time-sensitive travel, multiple passengers, or access to remote areas of West Virginia are factors. However, with modern alternatives like drones for certain tasks and the option of ground travel in many cases, it’s fair to question whether every flight is a necessary use of taxpayer funds.

### Instead of using State aircraft for some of these trips ... couldn't staff just use drones, fly commercial, drive (or be driven), or meet remotely via Zoom or similar?
Yes.

### How can I access the original records in the condition they were released?
See the [public/datasources folder](https://github.com/AustinDizzy/wv-gov-flights/master/public/datasources) or the [Data Sources](https://wv-gov-flights.fly.dev) page to access public records released by the respective agencies.

### What is the "Justification for flying to Lewisburg" field for?
The "Justification for flying to Lewisburg" field (or "Lewisburg Justification") contains text entered by the WV Governor's Office during Jim Justice's incumbency to justify State plane flights from Charleston (the home base) to Lewisburg (under 80 nautical miles) to transport Justice from his personal residence. This practice was documented in response to a 2020 WV Ethics Commission ruling. See the commission ruling in [WV Ethics Commission AO 2020-04](https://ethics.wv.gov/SiteCollectionDocuments/PDF%20Advisory%20Opinions/2020-Opinions/AO%202020-04%20Governor.pdf) and the Governor's Office legal memo in pages 15-16 in [the Governor's Office Response to Feb 2, 2024 FOIA Request](https://wv-gov-flights.pages.dev/datasources/wv-governors-office/FOIA%20Response-%20Siford-%201-10-25.pdf) for more context.