class Solution:
    def cloneGraph(self, node: 'Node') -> 'Node':
        if not node:
            return None
        
        # Dictionary to store original node -> cloned node mapping
        cloned = {}
        
        def dfs(node):
            # If we've already cloned this node, return the clone
            if node in cloned:
                return cloned[node]
            
            # Create a clone of the current node
            clone = Node(node.val)
            cloned[node] = clone
            
            # Recursively clone all neighbors
            for neighbor in node.neighbors:
                clone.neighbors.append(dfs(neighbor))
            
            return clone
        
        return dfs(node)