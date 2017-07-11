            HashSet<CGNode> nodes = new HashSet();
            Iterator var4 = fullCG.iterator();

            while(var4.hasNext()) {
                CGNode n = (CGNode)var4.next();
                nodes.add(n);
            }

            HashSet<CGNode> nodesToRemove = new HashSet();
            Iterator var5 = nodes.iterator();

            while(var5.hasNext()) {
                CGNode node = (CGNode)var5.next();
                Iterator var7 = this.filter.iterator();

                while(var7.hasNext()) {
                    Atom method = (Atom)var7.next();
                    if(node.getMethod().getName().equals(method)) {
                        nodesToRemove.add(node);
                    }
                }
            }