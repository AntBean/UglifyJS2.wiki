function getToken(arr){
	var token = "";

	for(var i = 5; i<= arr.length-1; i++){
		token += String.fromCharCode(arr[i]);
	}

	console.log(token);
}