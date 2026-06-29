# Marketpro
<!DOCTYPE html>
<html lang="bg">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>MarketPro - Онлайн маркетинг</title>

<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial,sans-serif;
}

body{
background:#f5f5f5;
color:#333;
}

header{
background:#0d6efd;
color:white;
padding:20px;
display:flex;
justify-content:space-between;
align-items:center;
}

nav a{
color:white;
text-decoration:none;
margin-left:20px;
font-weight:bold;
}

.hero{
background:linear-gradient(135deg,#0d6efd,#00c6ff);
color:white;
text-align:center;
padding:80px 20px;
}

.hero h1{
font-size:48px;
margin-bottom:20px;
}

.hero p{
font-size:20px;
margin-bottom:30px;
}

.btn{
background:white;
color:#0d6efd;
padding:15px 30px;
border-radius:30px;
text-decoration:none;
font-weight:bold;
}

.products{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
gap:20px;
padding:50px;
}

.card{
background:white;
border-radius:15px;
overflow:hidden;
box-shadow:0 5px 15px rgba(0,0,0,.15);
transition:.3s;
}

.card:hover{
transform:translateY(-8px);
}

.card img{
width:100%;
height:220px;
object-fit:cover;
}

.card h3{
padding:15px;
}

.card p{
padding:0 15px 20px;
}

.card button{
margin:15px;
padding:12px;
width:calc(100% - 30px);
background:#0d6efd;
color:white;
border:none;
border-radius:8px;
cursor:pointer;
}

footer{
background:#222;
color:white;
text-align:center;
padding:30px;
margin-top:50px;
}
</style>

</head>
<body>

<header>
<h2>MarketPro</h2>

<nav>
<a href="#">Начало</a>
<a href="#">Продукти</a>
<a href="#">Услуги</a>
<a href="#">Контакти</a>
</nav>

</header>

<section class="hero">
<h1>Увеличете продажбите си онлайн</h1>
<p>Маркетинг, реклама и професионално представяне на продукти.</p>
<a href="#" class="btn">Разгледай продуктите</a>
</section>

<section class="products">

<div class="card">
<img src="https://picsum.photos/400/300?1">
<h3>Памперси за бебета</h3>
<p>Нежност и защита през целия ден.</p>
<button>Купи сега</button>
</div>

<div class="card">
<img src="https://picsum.photos/400/300?2">
<h3>Козметика</h3>
<p>Професионални продукти за красота.</p>
<button>Поръчай</button>
</div>

<div class="card">
<img src="https://picsum.photos/400/300?3">
<h3>Спортни продукти</h3>
<p>Всичко необходимо за активен живот.</p>
<button>Виж повече</button>
</div>

</section>

<footer>
<p>© 2026 MarketPro | Онлайн маркетинг и реклама</p>
</footer>

</body>
</html>
