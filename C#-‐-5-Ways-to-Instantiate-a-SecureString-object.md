`string password = "abc123";`

## Method 1
`SecureString secureStringMethod1 = new();`  
`secureStringMethod1.AppendChar('a');`  
`secureStringMethod1.AppendChar('b');`  
`secureStringMethod1.AppendChar('c');`  
`secureStringMethod1.AppendChar('1');`  
`secureStringMethod1.AppendChar('2');`  
`secureStringMethod1.AppendChar('3');`  
`secureStringMethod1.MakeReadOnly();`  

## Method 2
`SecureString secureStringMethod2 = new NetworkCredential("", password).SecurePassword;`  
`secureStringMethod2.MakeReadOnly();`  

## Method 3
`SecureString secureStringMethod3 = new();`  
`foreach (char c in password) { secureStringMethod3.AppendChar(c) };`  
`secureStringMethod3.MakeReadOnly();`  

## Method 4
`SecureString secureStringMethod4 = new();`  
`Array.ForEach(password.ToArray(), secureStringMethod4.AppendChar);`  
`secureStringMethod4.MakeReadOnly();`  

## Method 5
`SecureString secureStringMethod5 = new();`  
`password.ToCharArray().ToList().ForEach(secureStringMethod5.AppendChar);`  
`secureStringMethod5.MakeReadOnly();`  
