1. Modify `include/clam/CrabDomain.hh`

   Add line:
   
        constexpr Type MY_NEW_DOM(13, "my-new-domain", "text description of the domain");
      
   Modify line:
   
      Add `MY_NEW_DOM` in `List`

2. Create a new file `include/clam/crab/domains/my_new_domain.hh` and define a new
   `typedef my_new_domain_t`

      See other files in `clam/crab/domains` for examples.

3. Modify `include/clam/crab/crab_domains.hh`:

   Add `#include <clam/crab/domains/my_new_domain.hh>`
   
4. Add an enum val for the new domain in `XClamDomain` in `lib/Clam/ClamOptions.def`

        clEnumValN(clam::CrabDomain::MY_NEW_DOMAIN, "my-new-domain",
		           "Here description"),

5. Register the domain:

   Add line: `REGISTER_DOMAIN(CrabDomain::MY_NEW_DOM, my_new_domain_t)`
   at the end of `lib/Clam.cc`.
   
6. Add the domain in `py/clam.py`, option `--crab-dom`
