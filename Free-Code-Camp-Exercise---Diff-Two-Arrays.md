function diffArray(arr1, arr2) {
  var newArr = [];
  // Same, same; but different.
  
  var i;
  var a1length = (arr1.length);
  var a2length = (arr2.length);
  if (a1length >= a2length){
    i = a2length;
    filterArr(arr2, arr1);
  }
  else
    {
      i = a1length;
      filterArr(arr1, arr2);
    }
  
 
  
  function filterArr(arrA, arrB){
  function newarrB(num){
  				return num !== arrA[x]; 
  				}
    for (var x = 0; x < i; x++){
       var numb = arrB.indexOf(arrA[x]);
        //console.log(numb);
        if (numb < 0){
        newArr.push(arrA[x]);
        }
        else
        {
         
        arrB = arrB.filter(newarrB);
        }
        
      }
      console.log(arrB);
      newArr = newArr.concat(arrB);
  }
  
  console.log(newArr)
}

diffArray([1, 2, 3, 6], [1, 2, 3, 4, 10, 5]);

