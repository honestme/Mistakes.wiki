class Replacement {
public:
    string replaceSpace(string iniString, int length) {
        const int replaceStringLen = 3;
        
        if(iniString.empty() || length <= 0 ||length > 1000)
        {
            printf("Invalid input!/n");
            return NULL;
            
        }
        
        int blankCount = 0;
        for(int i = 0; i < length; ++i)
        {
          	  if(iniString[i] == ' ')
              {
                  ++ blankCount;
              }
        }
        
        int newLength = length + blankCount * (replaceStringLen - 1);
        int oldLen = length - 1;
        int newLen = newLength - 1;
        while(oldLen >= 0 && newLen >= oldLen)
        {
            if(iniString[oldLen] != ' ')
            {
                iniString[newLen--] = iniString[oldLen];
                
            }
            else
            {
                
                iniString[newLen--] = '0';
            	iniString[newLen--] = '2';
            	iniString[newLen--] = '%';
            	
            }
            --oldLen;
        }
        
        return iniString;
        
        // write code here
    }
};

Mistakes:

