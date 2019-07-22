# Uncommon Words from Two Sentences -- Java

We are given two sentences A and B. (A sentence is a string of space separated words. Each word consists only of lowercase letters.)

A word is uncommon if it appears exactly once in one of the sentences, and does not appear in the other sentence.

Return a list of all uncommon words.

You may return the list in any order.

Example
Example 1:

Input: A = "this apple is sweet", B = "this apple is sour"
Output: ["sweet","sour"]
Example 2:

Input: A = "apple apple", B = "banana"
Output: ["banana"]
Notice
0 <= A.length <= 200
0 <= B.length <= 200
A and B both contain only spaces and lowercase letters.
## Some thoughts:

We use a hashmap to store the given two sentences A and B. The uncommon word will be appear only once. Traverse the keyset and find the word, and add to the return list.
The time complexity would be O(m + n), m is the length of String A and n is the length of String B. 
The space complexity would also be O(m + n); 

## code:
public class Solution {
    /**
     * @param A: Sentence A
     * @param B: Sentence B
     * @return: Uncommon Words from Two Sentences
     */
    public String[] uncommonFromSentences(String A, String B) {
        // Write your code here.
        String[] a = A.split(" ");
        String[] b = B.split(" ");
        
        HashMap<String, Integer> map = new HashMap<>();
        for(String word : a){
            map.put(word, map.getOrDefault(word, 0) + 1);
        }
        for(String word : b){
            map.put(word, map.getOrDefault(word, 0) + 1);
        }
        
        List<String> res = new ArrayList<String>();
        for(String word : map.keySet()){
            if(map.get(word) == 1){
                res.add(word);
            }
        }
        
        return res.toArray(new String[res.size()]);
    }
}
