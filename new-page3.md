function decrypt(s){
	var result = deBC(s);
	console.log(result);
	var h = [result[10], [result[11], result[12]], [result[2], result[3]]];
	var bol = debsi2(result[6],result[7]);//debsi2()
	var pc = debsi2(result[4],result[5]); //debsi2()

	console.log("pc is ");
	console.log(pc);

	var c = result.slice(result.length - bol);

	var dC=[];
	var start = 0;
	for(var i = 0; i<= pc -1; i++){
		var  c0 = c.slice(start, start + 4);
		var cur_len = debsi2(c0[2],c0[3]); //debsi2()
		var a = c.slice(start + 4, start + 4 + cur_len );

		start = start + 4 + cur_len;

		var nc1 = denc1(a);
		dC.push(c0.concat(nc1));
	}

	getToken(dC[dC.length-1]);


	console.log(dC);
}