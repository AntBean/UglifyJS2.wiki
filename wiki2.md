		else if(t[0] == 5 && t[1] == 1){
			console.log("event mouse down");

			if(t[4] != 0){
				var id = "";

				for(var j=16; j<= 16 + t[4] -1; j++){
					id += String.fromCharCode(t[j]);
				}

				console.log("target id %s", id);

			}else{
				console.log("target id is empty");
			}

			if(t[10] != 0){
				var href = "";

				for(var j= 16 + t[4]; j <= 16 + t[4] + t[10] -1; j++){
					href += String.fromCharCode(t[j]);
				}

				console.log("click href %s", href);

			}else{
				console.log("click href empty");
			}

			console.log("click which %d ", t[9]);

			var clientX = debsi2(t[5], t[6]);
			var clientY = debsi2(t[7], t[8]);

			console.log("clientX %d, clientY %d", clientX, clientY);

			var duration = debsi4(t[11], t[12], t[13], t[14]);
			console.log("duration %d", duration);			

		}