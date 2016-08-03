function denc1(s){
	var result = [];
	for(var i = 0; i<= s.length-1; i++)
	{
		if(i == 0){
			result.push((s[i])^205);
		}
		else{
			result.push(s[i]^(s[i-1] -1));
		}
	}
	
	return result;	
}


function debsi2(l, m){
	return l*256+m;
}
