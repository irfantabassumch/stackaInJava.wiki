<!doctypehtml>
<html>
<head>
<script language="javascript">
function validation()
{
	var name=document.getElementById("name").value;
	var Fname=document.getElementById("Fname").value;
	var CNIC=document.getElementById("CNIC").value;
	var ph=document.getElementById("ph").value;
	var address=document.getElementById("address").value;
	var email=document.getElementById("email").value;
	var pass=document.getElementById("pass").value;
	if(name=="")
	alert("please Enter your name");
	else if(Fname=="")
	alert("please Enter your father  name");
	else if(CNIC=="")
	alert("please Enter your CNIC Number");
	else if(ph=="")
	alert("please Enter your phone number");
	else if(address=="")
	alert("please Enter your address");
	else if(email=="")
	alert("please Enter password of Email");
	else if(pass=="")
	alert("please Enter password of Email");
	else 
	alert("Well done you are successful");
}
</script>
</head>
<body bgcolor="greenyellow">
			<form>
					<label>Name:<label /><br />
					<input type="text" id="name"><br />
					<label>F Name:<label><br/>
					<input type="text" id="Fname"><br />
					<label>CNIC:<label><br/>
					<input type="text" id="CNIC"><br />
					<label>Ph:<label><br/>
					<input type="text" id="ph"><br />
					<label>Address:<label><br/>
					<input type="text" id="address"><br />
					<label>Email:<label><br/>
					<input type="text" id="email"><br />
					<label>password:<label><br/>
					<input type="text" id="pass"><br />
					<input type="button" value="submit" onclick="validation()"><br />
				</form>		
</body>
</html>