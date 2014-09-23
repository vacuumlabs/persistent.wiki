## Design

In the following part, `Structure` stands for any of `Map`, `Set`, `Vector`.

### Interface

There are several interfaces for each `Structure`:
`PersistentStructure` and `TransientStructure` that both
implement `ReadStructure`.

#### `ReadStructure`

Declares the common, read-only interface.

#### `PersistentStructure`

Declares methods for creating mutated copies that has form
of `PersistentStructure someMethod(...)`.

Moreover, some mass operations are provided.
(For example, `union`, `intersection`)

#### `TransientStructure`
*Transient* data structure is a mutable structure, that can be effectively
converted to/from the persistent data structure. The purpose of this is to gain some speedup while
still working with Persistents. The typical worflow is as follows:

    var trans = pers.asTransient(); // this conversion is O(1), i.e. really fast
    // do a lot of mutations on trans
    // methods named 'void doSomething' are used for such mutating
    Persistent result = trans.asPersistent(); // also O(1), also fast
    // once .asPersistent was called, you cannot modify transient anymore. 
    // If you try doing it, you'll get an exception

The other possibility (to achieve the same goal) is to use a
`PersistentStructure.withTransient(modifier)`.

### Equality and hash

Two persistent structures are equal if they carry the equal data.
This allows them to be used as map keys - the key is the data in the context,
not the object itself.

Two transient structures are equal in the standard meaning of a word - if they are the same object.

The hash code is consistent with the equality operator.

## Example

    import 'package:persistent/persistent.dart';
    
    main() {
     
      // Persistency:
      
      final map1 = new PersistentMap.fromMap({"a":1, "b":2});
      final map2 = new PersistentMap.fromMap({"b":3, "c":4});
      
      print(map1["a"]); // 1
      print(map1.lookup("b")); // 2
      print(map1.lookup("c", orElse: ()=>":(")); // :(
      
      print(map1.insert("c", 3)); // {a: 1, b: 2, c: 3}
      print(map1.insert("d", 4)); // {a: 1, b: 2, d: 4}
      
      final map3 = map2.insert("c", 3, (x,y) => x+y);
      print(map3.delete("b")); // {c: 7}
      print(map3.delete("a", safe: true)); // {b: 3, c: 7}
      
      print(map1); // {a: 1, b: 2}
      print(map2); // {b: 3, c: 4}
      print(map3); // {b: 3, c: 7}
      
      // Transiency:
      
      final vector1 = new PersistentVector.from(["x", "y"]);
      
      print(vector1.push("z")); // (x, y, z)
      print(vector1.push("q")); // (x, y, q)
      
      var temp = vector1.asTransient();
      temp.doPush("z");
      temp.doPush("q");
      temp[1] = "Y";
      final vector2 = temp.asPersistent();
      
      final vector3 = vector2.withTransient((TransientVector v){
        v.doSet(2, "Z");
        v.doPop();
        v[0] = "X";
      });
      
      print(vector1); // (x, y)
      print(vector2); // (x, Y, z, q)
      print(vector3); // (X, Y, Z)
      
      // Features
      
      print(map1.toList()); // [Pair(a, 1), Pair(b, 2)]
      
      final set1 = new PersistentSet.from(["a", "b"]);
      final set2 = new PersistentSet.from([1, 2, 3]);
      print((set1 * set2).toList());
      // [Pair(a, 2), Pair(a, 1), Pair(b, 3), Pair(b, 2), Pair(b, 1), Pair(a, 3)]
      
    }
