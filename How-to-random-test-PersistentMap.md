    doTest(){
    
      assertInstancesAreSame(Map impls){
        Map prevInst;
        for(String name in impls.keys){
          Map inst = impls[name];
          if(prevInst != null) {
            assertDeeplyEquals(prevInst['instance'], inst['instance']);
          }
          prevInst = inst;
        }
      }
    
      Map impls = {
          'persistent': {
            'create': () => new PersistentMap(),
            'bulkInsert': (PersistentMap me, Map updateWith) =>
                updateWith.forEach((k,v) => me = me.insert(k, v)),
            'bulkDelete': (PersistentMap me, List keys) =>
                keys.forEach((k) => me = me.delete(k)),
            'deepCopy': (PersistentMap me) => me
      }
          //TODO write impementations of plain Map, TransientMap and
          // PersistentMap that uses Transient for bulk changes.
      };
    
      Map oldImpls;
    
      //list of all implementations we are going to use
      impls.forEach((name, impl){
        impl['instance'] = impl['create']();
      });
    
    
      List allKeys = [];
      List allValues = [];
    
      for(int i=0;i<10000;i++){
        allKeys.add('hello$i');
        allValues.add('world$i');
      }
    
      for(int i=0;i<operationCount;i++){
        // flip a coin, whether you want to perform bulk insert, or bulk delete
        // generate a random collection of keys(&values) which you want to insert/delete
        // if inserting, insert cca random(0, allValues.length) elements
        // if deleting, delete random(0, keys.length) elements
        // do perform operation on all instances
    
        assertInstancesAreSame(impls);
        assertInstancesAreSame(oldImpls);
    
        //TODO: adjust constant according to how fast the test runs
        if(probability(0.001)){
          impls.forEach((name, impl){
            oldImpls[name]['instance'] = impl['dedpCopy'](impl['instance']);
          });
        }
      }
    }
