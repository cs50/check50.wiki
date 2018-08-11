```
{  
   "results":[  
      {  
         "name":"exists",
         "description":"caesar.c exists.",
         "status":true,
         "log":[  
            "checking that caesar.c exists..."
         ],
         "cause":null,
         "data":{  

         },
         "dependency":null
      },
      {  
         "name":"compiles",
         "description":"caesar.c compiles.",
         "status":false,
         "log":[  
            "running clang caesar.c -o caesar -std=c11 -ggdb -lm -lcs50...",
            "checking that program exited with status 0..."
         ],
         "cause":{  
            "rationale":"expected exit code 0, not 1",
            "help":null
         },
         "data":{  

         },
         "dependency":"exists"
      },
      {  
         "name":"encrypts_a_as_b",
         "description":"encrypts \"a\" as \"b\" using 1 as key",
         "status":null,
         "log":[  

         ],
         "cause":{  
            "rationale":"can't check until a frown turns upside down"
         },
         "data":{  

         },
         "dependency":"compiles"
      },
      {  
         "name":"encrypts_barfoo_as_yxocll",
         "description":"encrypts \"barfoo\" as \"yxocll\" using 23 as key",
         "status":null,
         "log":[  

         ],
         "cause":{  
            "rationale":"can't check until a frown turns upside down"
         },
         "data":{  

         },
         "dependency":"compiles"
      },
      {  
         "name":"encrypts_BARFOO_as_EDUIRR",
         "description":"encrypts \"BARFOO\" as \"EDUIRR\" using 3 as key",
         "status":null,
         "log":[  

         ],
         "cause":{  
            "rationale":"can't check until a frown turns upside down"
         },
         "data":{  

         },
         "dependency":"compiles"
      },
      {  
         "name":"encrypts_BaRFoo_FeVJss",
         "description":"encrypts \"BaRFoo\" as \"FeVJss\" using 4 as key",
         "status":null,
         "log":[  

         ],
         "cause":{  
            "rationale":"can't check until a frown turns upside down"
         },
         "data":{  

         },
         "dependency":"compiles"
      },
      {  
         "name":"encrypts_barfoo_as_onesbb",
         "description":"encrypts \"barfoo\" as \"onesbb\" using 65 as key",
         "status":null,
         "log":[  

         ],
         "cause":{  
            "rationale":"can't check until a frown turns upside down"
         },
         "data":{  

         },
         "dependency":"compiles"
      },
      {  
         "name":"checks_for_handling_non_alpha",
         "description":"encrypts \"world, say hello!\" as \"iadxp, emk tqxxa!\" using 12 as key",
         "status":null,
         "log":[  

         ],
         "cause":{  
            "rationale":"can't check until a frown turns upside down"
         },
         "data":{  

         },
         "dependency":"compiles"
      },
      {  
         "name":"handles_no_argv",
         "description":"handles lack of argv[1]",
         "status":null,
         "log":[  

         ],
         "cause":{  
            "rationale":"can't check until a frown turns upside down"
         },
         "data":{  

         },
         "dependency":"compiles"
      }
   ],
   "version":"3.0.0"
}
```