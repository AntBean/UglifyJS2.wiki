Welcome to the UglifyJS2 wiki!
function deBC(s){
    var result = [];
	for(var i = 0; i<= s.length-1; i++)
	{
		result.push(s.charCodeAt(i));
	}
	
	return result;
}

function denc(s){
	var result = [];
	for(var i = 0; i<= s.length-1; i++)
	{
		if(i == 0){
			result.push((s.charCodeAt(i))^205);
		}
		else{
			result.push(s.charCodeAt(i)^(s.charCodeAt(i-1) -1));
		}
	}
	console.log(result);
	return result;
}
