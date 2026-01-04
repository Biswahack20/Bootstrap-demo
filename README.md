<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>pricing</title>
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/css/bootstrap.min.css">
</head>
<body>
    <div class="container text-center " >
        <h2>Pricing</h2>
        <p>please check out our most effective payment models</p>
        <div class="row text-center justify-content-evenly">  
        <div class="card" style="width: 18rem;"> 
            <div class=" card-header bg-primary"><h4>Free</h4></div>
            <div class="card-body bg-primary bg-opacity-10">
            <h1 class="card-title">$0 / mo</h1>  
            <ul class="list-unstyled">
                <li>10 users included</li> 
                <li>2 GB of storage</li> 
                <li>Email support</li> 
            </ul>
            <button  class="btn btn-outline-primary" id="bn1">Sign up for free</button> 
           </div>
           </div> 
        
        <div class="card" style="margin-left: 20px; width: 18rem;">
            <div class=" card-header bg-secondary"><h4>Pro</h4></div>
            <div class="card-body bg-secondary bg-opacity-10">
            <h1 class="card-title">$15 / mo</h1>  
            <ul class="list-unstyled">
                <li>20 users included</li> 
                <li>10 GB of storage</li> 
                <li>Priority email support</li> 
            </ul>
            <button  class="btn btn-outline-secondary" id="bn2">Get started</button>  
            </div>
            </div>
            <div class="card" style="margin-left: 20px; width: 18rem; ">
                <div class=" card-header bg-success"><h4>Enterprise</h4></div>
                <div class="card-body bg-success bg-opacity-10">
                <h1 class="card-title">$29 / mo</h1>  
                <ul class="list-unstyled">
                    <li>50 users included</li> 
                    <li>50 GB of storage</li> 
                    <li>24/7 phone support</li> 
                </ul>
                <button  class="btn btn-outline-success" id="bn3">Contact us</button>  
                </div>
            </div>
        </div>
        </div>
    </div>
    <div id ="al"></div>
    <div id="al2"></div>
    <div id="al3"></div>
    <script>
    const alertPlaceholder1 = document.getElementById('al');

const appendAlert = (message, type) => {
  const wrapper = document.createElement('div')
  wrapper.innerHTML = [
    `<div class="alert alert-${type} alert-dismissible" role="alert">`,
    `   <div>${message}</div>`,
    '   <button type="button" class="btn-close" data-bs-dismiss="alert" aria-label="Close"></button>',
    '</div>'
  ].join('')

  alertPlaceholder1.append(wrapper)
}
const buttons=[
    document.getElementById('bn1'),
    document.getElementById('bn2'),
    document.getElementById('bn3')
]
function disableotherbuttons(btn1,btn2,clickedbtn){
    buttons.forEach((btn)=>{
        if(btn!==clickedbtn){
            btn.disabled=true;
        }
    })
}

const alertTrigger = document.getElementById('bn1')
if (alertTrigger) {
  alertTrigger.addEventListener('click', (e) => {
    appendAlert('You have successfully signed up for the Free plan!', 'primary')
    disableotherbuttons(e.target);
  })
}

const alertTrigger2 = document.getElementById('bn2')
if (alertTrigger2) {
  alertTrigger2.addEventListener('click', () => {
    appendAlert('You have successfully signed up for the Pro plan!', 'secondary')
    disableotherbuttons(e.target);
  })
}

const alertTrigger3 = document.getElementById('bn3')
if (alertTrigger3) {
  alertTrigger3.addEventListener('click', () => {
    appendAlert('You have successfully signed up for the Enterprise plan!', 'success')
    disableotherbuttons(e.target);
  })
}
    </script>
  <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/js/bootstrap.bundle.min.js"></script>  
</body>
</html>