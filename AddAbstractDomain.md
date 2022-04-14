1. Modify https://github.com/seahorn/clam/blob/master/include/clam/CrabDomain.hh

   Add line:
   
        constexpr Type MY_NEW_DOM(13, "my-new-domain", "text description of the domain");
      
   Modify line:
   
      Add `MY_NEW_DOM` in `List`

   
2. Add an enum val for the new domain in `XClamDomain` in https://github.com/seahorn/clam/blob/master/lib/Clam/ClamOptions.def:

        clEnumValN(clam::CrabDomain::MY_NEW_DOMAIN, "my-new-domain", "Here description")
		           
3. Create a new file `my_new_domain.hh` in the directory https://github.com/seahorn/clam/tree/master/lib/Clam/crab/domains and define
   a new typedef `my_new_domain_t`.  See other `.hh` files as examples. 

4. Create a new file `my_new_domain.cc` in the same directory with the content:

        bool register_my_new_domain() {
           auto &map = DomainRegistry::getFactoryMap();	
           clam_abstract_domain val(std::move(my_new_domain_t()));
           bool res = map.insert({clam::CrabDomain::MY_NEW_DOMAIN, val}).second;
           return res;	
        }
   See other `.cc` files as examples.

5. Add the following line in function `registerAllDomains` in https://github.com/seahorn/clam/blob/master/lib/Clam/RegisterAnalysis.cc:

        void DomainRegistry::registerAllDomains() {
           register_interval_domain();
           register_ric_domain();
           ...
           register_my_new_domain();
        }


   
6. Add the domain in `py/clam.py`, option `--crab-dom`
