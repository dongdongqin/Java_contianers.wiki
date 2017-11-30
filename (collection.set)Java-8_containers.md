Collection extend Iterable interface which uses Iterator<T> iterator() uniformly
 List:
 set:
 Deque:
 Queue: 
 stack:
Map is another container:

Thus, let us firstly explore the set interface.
1. SortedSet extend set
2. NavigableSet extend SortedSet
3. AbstractSet implement set
4. LinkedHashSet
5. HashSet
6. TreeSet implement NavigableSet

What I try to focus on is treeSet, hashSet, LinkedHashSet:

TreeSet: 
From what we beginning, I need to say that TreeMap which implement comparator. Thus the key is sored. 
However, TreeMap is not balance tree. Please see the treeMap put method, it is very funny, I think. It is amazing,
However, I still do not think it is balanced tree, especially for this kind of black and red tree. I love that code
which implement the method.

public V put(K var1, V var2) {
        TreeMap.Entry var3 = this.root;
        if(var3 == null) {
            this.compare(var1, var1);
            this.root = new TreeMap.Entry(var1, var2, (TreeMap.Entry)null);
            this.size = 1;
            ++this.modCount;
            return null;
        } else {
            Comparator var6 = this.comparator;
            int var4;
            TreeMap.Entry var5;
            if(var6 != null) {
                do {
                    var5 = var3;
                    var4 = var6.compare(var1, var3.key);
                    if(var4 < 0) {
                        var3 = var3.left;
                    } else {
                        if(var4 <= 0) {
                            return var3.setValue(var2);
                        }

                        var3 = var3.right;
                    }
                } while(var3 != null);
            } else {
                if(var1 == null) {
                    throw new NullPointerException();
                }

                Comparable var7 = (Comparable)var1;

                do {
                    var5 = var3;
                    var4 = var7.compareTo(var3.key);
                    if(var4 < 0) {
                        var3 = var3.left;
                    } else {
                        if(var4 <= 0) {
                            return var3.setValue(var2);
                        }

                        var3 = var3.right;
                    }
                } while(var3 != null);
            }

            TreeMap.Entry var8 = new TreeMap.Entry(var1, var2, var5);
            if(var4 < 0) {
                var5.left = var8;
            } else {
                var5.right = var8;
            }

            this.fixAfterInsertion(var8);
            ++this.size;
            ++this.modCount;
            return null;
        }
    }





   


 
