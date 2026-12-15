# Moglix#include <iostream>
#include <stack>
#include <string>
#include <algorithm>
using namespace std;

class Solution {
public:
    int longestValidParentheses(string s) {
        stack<int> st;
        st.push(-1);

        int maxLength = 0;

        for (int i = 0; i < s.length(); i++) {

            if (s[i] == '(') {
                st.push(i);
            }
            else {
                st.pop();

                if (st.empty()) {
                    st.push(i);
                }
                else {
                    int length = i - st.top();
                    maxLength = max(maxLength, length);
                }
            }
        }

        return maxLength;
    }
};

int main() {
    Solution obj;

    string s;
    cin >> s;

    cout << obj.longestValidParentheses(s);

    return 0;
}
