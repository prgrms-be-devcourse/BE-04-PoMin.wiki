
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta http-equiv="X-UA-Compatible" content="IE=edge">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="generator" content="Asciidoctor 2.0.20">
<meta name="author" content="Pomin-Owner">

<link rel="stylesheet" href="https://fonts.googleapis.com/css?family=Open+Sans:300,300italic,400,400italic,600,600italic%7CNoto+Serif:400,400italic,700,700italic%7CDroid+Sans+Mono:400,700">

<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/4.7.0/css/font-awesome.min.css">
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/9.18.3/styles/github.min.css">
</head>
<body class="article toc2 toc-left">
<div id="header">
<h1>API Docs</h1>
<div class="details">
<span id="author" class="author">Pomin-Owner</span><br>
</div>
<div id="toc" class="toc2">
<div id="toctitle">API</div>
<ul class="sectlevel1">
<li><a href="#_store">Store</a>
<ul class="sectlevel2">
<li><a href="#_store_save">store : save</a></li>
<li><a href="#_category_save">category : save</a></li>
<li><a href="#_image_save">image : save</a></li>
<li><a href="#_info_update">info : update</a></li>
<li><a href="#_info_delete">info : delete</a></li>
<li><a href="#_phone_number_update">phone-number : update</a></li>
<li><a href="#_phone_number_delete">phone-number : delete</a></li>
</ul>
</li>
<li><a href="#_menu">Menu</a>
<ul class="sectlevel2">
<li><a href="#_menu_save">menu : save</a></li>
<li><a href="#_menu_update">menu : update</a></li>
</ul>
</li>
<li><a href="#_option_group">Option Group</a>
<ul class="sectlevel2">
<li><a href="#_option_group_save">Option Group : save</a></li>
<li><a href="#_option_group_update">Option Group : update</a></li>
<li><a href="#_option_group_find">Option Group : find</a></li>
<li><a href="#_option_group_delete">Option Group : delete</a></li>
</ul>
</li>
<li><a href="#_option">Option</a>
<ul class="sectlevel2">
<li><a href="#_option_save">Option : save</a></li>
<li><a href="#_option_update">Option : update</a></li>
<li><a href="#_option_find">Option : find</a></li>
<li><a href="#_option_delete">Option : delete</a></li>
</ul>
</li>
<li><a href="#_order">Order</a>
<ul class="sectlevel2">
<li><a href="#_order_approve">Order : approve</a></li>
<li><a href="#_order_reject">Order : reject</a></li>
<li><a href="#_order_receive">Order : receive</a></li>
<li><a href="#_order_ready">Order : ready</a></li>
<li><a href="#_order_today_orders">Order : today-orders</a></li>
</ul>
</li>
<li><a href="#_settlement">Settlement</a>
<ul class="sectlevel2">
<li><a href="#_settlement_by_order">Settlement : by-order</a></li>
<li><a href="#_settlement_by_store">Settlement : by-store</a></li>
</ul>
</li>
</ul>
</div>
</div>
<div id="content">
<div class="sect1">
<h2 id="_store"><a class="link" href="#_store">Store</a></h2>
<div class="sectionbody">
<div class="sect2">
<h3 id="_store_save"><a class="link" href="#_store_save">store : save</a></h3>
<div class="sect3">
<h4 id="_store_save_http_request"><a class="link" href="#_store_save_http_request">HTTP request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code class="language-http hljs" data-lang="http">POST /api/v1/stores?_csrf=0VVpnOZ-yDZL7fbxwRRwMm0BMZWNejBJZN7nHE6qUwVfQ4KVtG0L-tVNrVdmj5LHpDlEVAllHKzrGAJkVrzRLy2cYTZrc7et HTTP/1.1
Content-Type: application/json;charset=UTF-8
Content-Length: 174
Host: localhost:8080

{"businessNumber":"1234567890","name":"가게이름","mainAddress":"서울특별시 가게동 주소구","detailAddress":"100동 108동","logoImage":"가게이미지URL.png"}</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="_store_save_http_response"><a class="link" href="#_store_save_http_response">HTTP response</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code class="language-http hljs" data-lang="http">HTTP/1.1 201 Created
Location: /api/v1/stores/1</code></pre>
</div>
</div>
</div>
</div>
<div class="sect2">
<h3 id="_category_save"><a class="link" href="#_category_save">category : save</a></h3>
<div class="sect3">
<h4 id="_category_save_http_request"><a class="link" href="#_category_save_http_request">HTTP request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code class="language-http hljs" data-lang="http">POST /api/v1/stores/1/categories?_csrf=rhksOuYyiRDFFlizR9WB4l0SYn85a8215NgSATHxjiJlaLafzS4aXt4F7yXoLmvVf_i10mlwTx0ICfSY3blwY1CQtkAHDteo HTTP/1.1
Content-Type: application/json;charset=UTF-8
Content-Length: 37
Host: localhost:8080

{"categories":["한식","도시락"]}</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="_category_save_http_response"><a class="link" href="#_category_save_http_response">HTTP response</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code class="language-http hljs" data-lang="http">HTTP/1.1 200 OK</code></pre>
</div>
</div>
</div>
</div>
<div class="sect2">
<h3 id="_image_save"><a class="link" href="#_image_save">image : save</a></h3>
<div class="sect3">
<h4 id="_image_save_http_request"><a class="link" href="#_image_save_http_request">HTTP request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code class="language-http hljs" data-lang="http">POST /api/v1/stores/1/store-images HTTP/1.1
Content-Type: multipart/form-data;charset=UTF-8; boundary=6o2knFse3p53ty9dmcQvWAIx1zInP11uCfbm
Host: localhost:8080

--6o2knFse3p53ty9dmcQvWAIx1zInP11uCfbm
Content-Disposition: form-data; name=image1; filename=test1.png
Content-Type: image/png

0bcd53c6-77f7-4fe6-b8c7-f18e2ebe6ed8
--6o2knFse3p53ty9dmcQvWAIx1zInP11uCfbm
Content-Disposition: form-data; name=image2; filename=test2.png
Content-Type: image/png

3e1416cd-9829-4f9c-87e5-0fc55d8c9a83
--6o2knFse3p53ty9dmcQvWAIx1zInP11uCfbm
Content-Disposition: form-data; name=image3; filename=test3.png
Content-Type: image/png

d03890d9-47b1-4f86-8739-bf2c7060e80d
--6o2knFse3p53ty9dmcQvWAIx1zInP11uCfbm--</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="_image_save_http_response"><a class="link" href="#_image_save_http_response">HTTP response</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code class="language-http hljs" data-lang="http">HTTP/1.1 200 OK</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="_image_save_request_parts"><a class="link" href="#_image_save_request_parts">Request parts</a></h4>
<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 50%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Part</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>image1</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">파일1</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>image2</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">파일2</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>image3</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">파일3</p></td>
</tr>
</tbody>
</table>
</div>
</div>
<div class="sect2">
<h3 id="_info_update"><a class="link" href="#_info_update">info : update</a></h3>
<div class="sect3">
<h4 id="_info_update_http_request"><a class="link" href="#_info_update_http_request">HTTP request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code class="language-http hljs" data-lang="http">PATCH /api/v1/stores/1/info?_csrf=WZ4OefQbvNIojivklnLjaIiZ5RyY2umMnCLL3ByGXHUyo6M4OK1rH8R42rMFuxnU8F_XDL_8yCWs7Y2hrRv7viTkOkVXkcUP HTTP/1.1
Content-Type: application/json;charset=UTF-8
Content-Length: 68
Host: localhost:8080

{"information":"가게 정보입니다. 테스트 용도입니다."}</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="_info_update_http_response"><a class="link" href="#_info_update_http_response">HTTP response</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code class="language-http hljs" data-lang="http">HTTP/1.1 200 OK</code></pre>
</div>
</div>
</div>
</div>
<div class="sect2">
<h3 id="_info_delete"><a class="link" href="#_info_delete">info : delete</a></h3>
<div class="sect3">
<h4 id="_info_delete_http_request"><a class="link" href="#_info_delete_http_request">HTTP request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code class="language-http hljs" data-lang="http">DELETE /api/v1/stores/1/info HTTP/1.1
Content-Type: application/json;charset=UTF-8
Host: localhost:8080</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="_info_delete_http_response"><a class="link" href="#_info_delete_http_response">HTTP response</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code class="language-http hljs" data-lang="http">HTTP/1.1 200 OK</code></pre>
</div>
</div>
</div>
</div>
<div class="sect2">
<h3 id="_phone_number_update"><a class="link" href="#_phone_number_update">phone-number : update</a></h3>
<div class="sect3">
<h4 id="_phone_number_update_http_request"><a class="link" href="#_phone_number_update_http_request">HTTP request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code class="language-http hljs" data-lang="http">PATCH /api/v1/stores/1/phone-numbers?_csrf=dSWASXTLE4ZlLL_hjbWgsEAxlsstVGEfl_98iL4h7XGRbnGzRRW2cBb7crBIGt2F6JiUiXhVu6oVZFgyrpsduosY1EGpXRfQ HTTP/1.1
Content-Type: application/json;charset=UTF-8
Content-Length: 29
Host: localhost:8080

{"phoneNumber":"01012345678"}</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="_phone_number_update_http_response"><a class="link" href="#_phone_number_update_http_response">HTTP response</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code class="language-http hljs" data-lang="http">HTTP/1.1 200 OK</code></pre>
</div>
</div>
</div>
</div>
<div class="sect2">
<h3 id="_phone_number_delete"><a class="link" href="#_phone_number_delete">phone-number : delete</a></h3>
<div class="sect3">
<h4 id="_phone_number_delete_http_request"><a class="link" href="#_phone_number_delete_http_request">HTTP request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code class="language-http hljs" data-lang="http">DELETE /api/v1/stores/1/phone-numbers HTTP/1.1
Content-Type: application/json;charset=UTF-8
Host: localhost:8080</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="_phone_number_delete_http_response"><a class="link" href="#_phone_number_delete_http_response">HTTP response</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code class="language-http hljs" data-lang="http">HTTP/1.1 200 OK</code></pre>
</div>
</div>
</div>
</div>
</div>
</div>
<div class="sect1">
<h2 id="_menu"><a class="link" href="#_menu">Menu</a></h2>
<div class="sectionbody">
<div class="sect2">
<h3 id="_menu_save"><a class="link" href="#_menu_save">menu : save</a></h3>
<div class="sect3">
<h4 id="_menu_save_http_request"><a class="link" href="#_menu_save_http_request">HTTP request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code class="language-http hljs" data-lang="http">POST /api/v1/menus HTTP/1.1
Content-Type: multipart/form-data;charset=UTF-8; boundary=6o2knFse3p53ty9dmcQvWAIx1zInP11uCfbm
Accept: application/json
Host: localhost:8080

--6o2knFse3p53ty9dmcQvWAIx1zInP11uCfbm
Content-Disposition: form-data; name=request
Content-Type: application/json

{"price":10000,"name":"메뉴이름","storeId":1,"info":"메뉴정보"}
--6o2knFse3p53ty9dmcQvWAIx1zInP11uCfbm
Content-Disposition: form-data; name=image; filename=image.png
Content-Type: image/png

5d65da82-3c25-451d-93f6-75c3224401f1
--6o2knFse3p53ty9dmcQvWAIx1zInP11uCfbm--</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="_menu_save_http_response"><a class="link" href="#_menu_save_http_response">HTTP response</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code class="language-http hljs" data-lang="http">HTTP/1.1 201 Created
Location: /api/v1/menus/1</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="_menu_save_request_parts"><a class="link" href="#_menu_save_request_parts">Request parts</a></h4>
<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 50%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Part</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>request</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">메뉴 등록 요청</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>image</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">메뉴 이미지</p></td>
</tr>
</tbody>
</table>
</div>
<div class="sect3">
<h4 id="_menu_save_request_part-request-fields"><a class="link" href="#_menu_save_request_part-request-fields">Request part-request-fields</a></h4>
<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 33.3333%;">
<col style="width: 33.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Path</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>name</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">메뉴 이름</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>info</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">메뉴 정보</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>price</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">메뉴 가격</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>storeId</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">가게 아이디</p></td>
</tr>
</tbody>
</table>
</div>
</div>
<div class="sect2">
<h3 id="_menu_update"><a class="link" href="#_menu_update">menu : update</a></h3>
<div class="sect3">
<h4 id="_menu_update_http_request"><a class="link" href="#_menu_update_http_request">HTTP request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code class="language-http hljs" data-lang="http">PUT /api/v1/menus/1 HTTP/1.1
Content-Type: multipart/form-data;charset=UTF-8; boundary=6o2knFse3p53ty9dmcQvWAIx1zInP11uCfbm
Accept: application/json
Host: localhost:8080

--6o2knFse3p53ty9dmcQvWAIx1zInP11uCfbm
Content-Disposition: form-data; name=request
Content-Type: application/json

{"price":10000,"name":"메뉴이름","storeId":1,"info":"메뉴정보"}
--6o2knFse3p53ty9dmcQvWAIx1zInP11uCfbm
Content-Disposition: form-data; name=image; filename=image.png
Content-Type: image/png

65402306-cc73-40b4-a24d-4ce9d3d54328
--6o2knFse3p53ty9dmcQvWAIx1zInP11uCfbm--</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="_menu_update_http_response"><a class="link" href="#_menu_update_http_response">HTTP response</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code class="language-http hljs" data-lang="http">HTTP/1.1 200 OK</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="_menu_update_request_parts"><a class="link" href="#_menu_update_request_parts">Request parts</a></h4>
<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 50%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Part</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>request</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">메뉴 등록 요청</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>image</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">메뉴 이미지</p></td>
</tr>
</tbody>
</table>
</div>
<div class="sect3">
<h4 id="_menu_update_request_part-request-fields"><a class="link" href="#_menu_update_request_part-request-fields">Request part-request-fields</a></h4>
<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 33.3333%;">
<col style="width: 33.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Path</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>name</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">메뉴 이름</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>info</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">메뉴 정보</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>price</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">메뉴 가격</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>storeId</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">가게 아이디</p></td>
</tr>
</tbody>
</table>
</div>
</div>
</div>
</div>
<div class="sect1">
<h2 id="_option_group"><a class="link" href="#_option_group">Option Group</a></h2>
<div class="sectionbody">
<div class="sect2">
<h3 id="_option_group_save"><a class="link" href="#_option_group_save">Option Group : save</a></h3>
<div class="sect3">
<h4 id="_option_group_save_http_request"><a class="link" href="#_option_group_save_http_request">HTTP request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code class="language-http hljs" data-lang="http">POST /api/v1/option-groups?_csrf=6nUiIXWYfSf3pA-y6AdjlNesq6SX4-VbVA0BtqxP3Jk5qTWw2hZBGUz5GRLakD6L3ypXre-Yhsak19N2bDozjpR-uKhbnwLS HTTP/1.1
Content-Type: application/json;charset=UTF-8
Content-Length: 75
Host: localhost:8080

{"name":"옵션 그룹 1","maxOptionCount":10,"required":false,"storeId":1}</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="_option_group_save_http_response"><a class="link" href="#_option_group_save_http_response">HTTP response</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code class="language-http hljs" data-lang="http">HTTP/1.1 201 Created
Location: /api/v1/option-groups/1</code></pre>
</div>
</div>
</div>
</div>
<div class="sect2">
<h3 id="_option_group_update"><a class="link" href="#_option_group_update">Option Group : update</a></h3>
<div class="sect3">
<h4 id="_option_group_update_http_request"><a class="link" href="#_option_group_update_http_request">HTTP request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code class="language-http hljs" data-lang="http">PUT /api/v1/option-groups/1?_csrf=V8P9hnQ7fjJ3kZ9q5JuN2LCWj86xJ0HG0jH6Krfx_axSEtXMY6DMs0BdGApaoK5c1La5uoihoqyFEXjr4wTKTIWUzJRrJLOu HTTP/1.1
Content-Type: application/json;charset=UTF-8
Content-Length: 56
Host: localhost:8080

{"name":"옵션 1","maxOptionCount":500,"required":true}</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="_option_group_update_http_response"><a class="link" href="#_option_group_update_http_response">HTTP response</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code class="language-http hljs" data-lang="http">HTTP/1.1 200 OK</code></pre>
</div>
</div>
</div>
</div>
<div class="sect2">
<h3 id="_option_group_find"><a class="link" href="#_option_group_find">Option Group : find</a></h3>
<div class="sect3">
<h4 id="_option_group_find_http_request"><a class="link" href="#_option_group_find_http_request">HTTP request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code class="language-http hljs" data-lang="http">GET /api/v1/option-groups/1?_csrf=qr3bj5e3QGnVgVMF_SR8I8EjvsivKn6go9I1VGRzADwpypVKn9zsvfXWd1n45WIwxQlIFPgbk_GeGk2NmrZWZ11EZVof-qB7 HTTP/1.1
Host: localhost:8080</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="_option_group_find_http_response"><a class="link" href="#_option_group_find_http_response">HTTP response</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code class="language-http hljs" data-lang="http">HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 139

{"optionGroup":{"name":"옵션 그룹 1","maxOptionCount":10,"required":false},"options":[{"name":"옵션 1","price":500,"selected":true}]}</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="_option_group_find_response_fields"><a class="link" href="#_option_group_find_response_fields">Response fields</a></h4>
<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 33.3333%;">
<col style="width: 33.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Path</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>optionGroup.name</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">옵션 그룹 이름</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>optionGroup.maxOptionCount</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">옵션 최대 선택 가능 개수</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>optionGroup.required</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Boolean</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">옵션 필수 선택 여부</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>options</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Array</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">옵션 정보 리스트</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>options[].name</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">옵션 이름</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>options[].price</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">옵션 가격</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>options[].selected</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Boolean</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">옵션 선택 여부</p></td>
</tr>
</tbody>
</table>
</div>
</div>
<div class="sect2">
<h3 id="_option_group_delete"><a class="link" href="#_option_group_delete">Option Group : delete</a></h3>
<div class="sect3">
<h4 id="_option_group_delete_http_request"><a class="link" href="#_option_group_delete_http_request">HTTP request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code class="language-http hljs" data-lang="http">DELETE /api/v1/option-groups/1 HTTP/1.1
Content-Type: application/x-www-form-urlencoded
Host: localhost:8080
Content-Length: 102

_csrf=rQJSbxUI3qqLPkcRKK1Gxs1fBLQofpYwyIVYZ63ucPyUTUqazztjWSw855mmC3YmGoBy9fhoKYxMGKUdq7xpU5WKQp-jfHio</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="_option_group_delete_http_response"><a class="link" href="#_option_group_delete_http_response">HTTP response</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code class="language-http hljs" data-lang="http">HTTP/1.1 200 OK</code></pre>
</div>
</div>
</div>
</div>
</div>
</div>
<div class="sect1">
<h2 id="_option"><a class="link" href="#_option">Option</a></h2>
<div class="sectionbody">
<div class="sect2">
<h3 id="_option_save"><a class="link" href="#_option_save">Option : save</a></h3>
<div class="sect3">
<h4 id="_option_save_http_request"><a class="link" href="#_option_save_http_request">HTTP request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code class="language-http hljs" data-lang="http">POST /api/v1/options?_csrf=UZd_zX2ULbqDCr4QBUpReGFh2pgPGxhjD_Y7v8Vr5y48iF2NMKJJ_RmtGtuubo91YWdlTVYE9_lpei9OaZJdh6MPhE0Lujno HTTP/1.1
Content-Type: application/json;charset=UTF-8
Content-Length: 65
Host: localhost:8080

{"name":"옵션 1","price":500,"selected":true,"optionGroupId":1}</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="_option_save_http_response"><a class="link" href="#_option_save_http_response">HTTP response</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code class="language-http hljs" data-lang="http">HTTP/1.1 201 Created
Location: /api/v1/options/1</code></pre>
</div>
</div>
</div>
</div>
<div class="sect2">
<h3 id="_option_update"><a class="link" href="#_option_update">Option : update</a></h3>
<div class="sect3">
<h4 id="_option_update_http_request"><a class="link" href="#_option_update_http_request">HTTP request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code class="language-http hljs" data-lang="http">PUT /api/v1/options/1?_csrf=izaFlKu3XhZV7UPDHpMCebn20xb3iSTJAaKlQHOmmaab4CZe6AXnrJrRZnR43iDzf742SN2Q_nSS7x3kN8OcchWe_ZWu2BI6 HTTP/1.1
Content-Type: application/json;charset=UTF-8
Content-Length: 47
Host: localhost:8080

{"name":"옵션 1","price":500,"selected":true}</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="_option_update_http_response"><a class="link" href="#_option_update_http_response">HTTP response</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code class="language-http hljs" data-lang="http">HTTP/1.1 200 OK</code></pre>
</div>
</div>
</div>
</div>
<div class="sect2">
<h3 id="_option_find"><a class="link" href="#_option_find">Option : find</a></h3>
<div class="sect3">
<h4 id="_option_find_http_request"><a class="link" href="#_option_find_http_request">HTTP request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code class="language-http hljs" data-lang="http">GET /api/v1/options/1?_csrf=RYgcNR1nN_hGg4N05OMjGbVkARmJQEcJBXTnvvbWxEoGiwhFd7ksUCUDVJlrsLpD1c4XeoxSLHvsd3MkMxDT3cPvpilluT51 HTTP/1.1
Host: localhost:8080</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="_option_find_http_response"><a class="link" href="#_option_find_http_response">HTTP response</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code class="language-http hljs" data-lang="http">HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 47

{"name":"옵션 1","price":500,"selected":true}</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="_option_find_response_fields"><a class="link" href="#_option_find_response_fields">Response fields</a></h4>
<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 33.3333%;">
<col style="width: 33.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Path</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>name</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">옵션 이름</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>price</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">옵션 가격</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>selected</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Boolean</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">옵션 선택 여부</p></td>
</tr>
</tbody>
</table>
</div>
</div>
<div class="sect2">
<h3 id="_option_delete"><a class="link" href="#_option_delete">Option : delete</a></h3>
<div class="sect3">
<h4 id="_option_delete_http_request"><a class="link" href="#_option_delete_http_request">HTTP request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code class="language-http hljs" data-lang="http">DELETE /api/v1/options/1 HTTP/1.1
Content-Type: application/x-www-form-urlencoded
Host: localhost:8080
Content-Length: 102

_csrf=StAmyrYArQEZ7c7UY68DpyHkvSUPAlUpzCI6krpUbLvLzRM7K7IfroJmmDQ01Pu2UoI3xRTVkBw7NWIE_xVbp41iXIr7qXJf</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="_option_delete_http_response"><a class="link" href="#_option_delete_http_response">HTTP response</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code class="language-http hljs" data-lang="http">HTTP/1.1 200 OK</code></pre>
</div>
</div>
</div>
</div>
</div>
</div>
<div class="sect1">
<h2 id="_order"><a class="link" href="#_order">Order</a></h2>
<div class="sectionbody">
<div class="sect2">
<h3 id="_order_approve"><a class="link" href="#_order_approve">Order : approve</a></h3>
<div class="sect3">
<h4 id="_order_approve_http_request"><a class="link" href="#_order_approve_http_request">HTTP request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code class="language-http hljs" data-lang="http">POST /api/v1/orders/1/approve?orderId=1&amp;_csrf=kp94uLHEpAEJXB-8zH2ckUkgwB8hiAm_0NYopJpk7QtO7I-NpfpKgIj2lWUka3qN_1CopX8W7X0Y7jCS4-NKwflW2Dh33-m- HTTP/1.1
Content-Type: application/json;charset=UTF-8
Content-Length: 26
Host: localhost:8080

{
  "cookingMinute" : 90
}</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="_order_approve_http_response"><a class="link" href="#_order_approve_http_response">HTTP response</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code class="language-http hljs" data-lang="http">HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 75

{
  "orderId" : 1,
  "estimatedCookingTime" : null,
  "receiptNumber" : 1
}</code></pre>
</div>
</div>
</div>
</div>
<div class="sect2">
<h3 id="_order_reject"><a class="link" href="#_order_reject">Order : reject</a></h3>
<div class="sect3">
<h4 id="_order_reject_http_request"><a class="link" href="#_order_reject_http_request">HTTP request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code class="language-http hljs" data-lang="http">POST /api/v1/orders/1/reject HTTP/1.1
Content-Type: application/json;charset=UTF-8
Host: localhost:8080</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="_order_reject_http_response"><a class="link" href="#_order_reject_http_response">HTTP response</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code class="language-http hljs" data-lang="http">HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 44

{
  "orderId" : 1,
  "rejectReason" : null
}</code></pre>
</div>
</div>
</div>
</div>
<div class="sect2">
<h3 id="_order_receive"><a class="link" href="#_order_receive">Order : receive</a></h3>
<div class="sect3">
<h4 id="_order_receive_http_request"><a class="link" href="#_order_receive_http_request">HTTP request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code class="language-http hljs" data-lang="http">POST /api/v1/orders?_csrf=j7m5q70lUNn9UKI9aaBCbYulLGlHUpDPKbGMwK_bo1cuIsgMu4GPnY0VYuvQNcBYXo12XerHAVEiMPPiGdO09MzskjFMQ6pu HTTP/1.1
Content-Type: application/json;charset=UTF-8
Content-Length: 360
Host: localhost:8080

{
  "id" : 1,
  "orderNumber" : "orderNumber",
  "requestedDetails" : "안맵게 해주세요",
  "totalPrice" : 30000,
  "customerPhoneNumber" : "01012345678",
  "reservationTime" : null,
  "orderedAt" : "2023-09-25T15:23:10.427697",
  "storeId" : 1,
  "payment" : {
    "id" : 1,
    "amount" : 10000,
    "status" : "COMPLETE",
    "provider" : "TOSS"
  }
}</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="_order_receive_http_response"><a class="link" href="#_order_receive_http_response">HTTP response</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code class="language-http hljs" data-lang="http">HTTP/1.1 204 No Content</code></pre>
</div>
</div>
</div>
</div>
<div class="sect2">
<h3 id="_order_ready"><a class="link" href="#_order_ready">Order : ready</a></h3>
<div class="sect3">
<h4 id="_order_ready_http_request"><a class="link" href="#_order_ready_http_request">HTTP request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code class="language-http hljs" data-lang="http">POST /api/v1/orders/1/ready HTTP/1.1
Content-Type: application/json;charset=UTF-8
Host: localhost:8080</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="_order_ready_http_response"><a class="link" href="#_order_ready_http_response">HTTP response</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code class="language-http hljs" data-lang="http">HTTP/1.1 200 OK</code></pre>
</div>
</div>
</div>
</div>
<div class="sect2">
<h3 id="_order_today_orders"><a class="link" href="#_order_today_orders">Order : today-orders</a></h3>
<div class="sect3">
<h4 id="_order_today_orders_http_request"><a class="link" href="#_order_today_orders_http_request">HTTP request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code class="language-http hljs" data-lang="http">GET /api/v1/orders/1/today?_csrf=jruoRUg8Zrk57D9rgwoNJNBd2yJdRHORTR-V3uQ1eleyjI9st43Mc38LVYwUjQ5bsyc5QeBr9kA4dxK8KHrwvdANSTPWuuxa HTTP/1.1
Content-Type: application/json;charset=UTF-8
Host: localhost:8080</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="_order_today_orders_http_response"><a class="link" href="#_order_today_orders_http_response">HTTP response</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code class="language-http hljs" data-lang="http">HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 235

[ {
  "orderNumber" : "orderNumber",
  "receiptNumber" : 1,
  "status" : null,
  "requestedDetails" : "안맵게 해주세요",
  "totalPrice" : 30000,
  "createdAt" : null,
  "customerPhoneNumber" : { },
  "reservationTime" : null
} ]</code></pre>
</div>
</div>
</div>
</div>
</div>
</div>
<div class="sect1">
<h2 id="_settlement"><a class="link" href="#_settlement">Settlement</a></h2>
<div class="sectionbody">
<div class="sect2">
<h3 id="_settlement_by_order"><a class="link" href="#_settlement_by_order">Settlement : by-order</a></h3>
<div class="sect3">
<h4 id="_settlement_by_order_http_request"><a class="link" href="#_settlement_by_order_http_request">HTTP request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code class="language-http hljs" data-lang="http">GET /api/v1/settlements/by-order/1 HTTP/1.1
Content-Type: application/json;charset=UTF-8
Host: localhost:8080</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="_settlement_by_order_http_response"><a class="link" href="#_settlement_by_order_http_response">HTTP response</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code class="language-http hljs" data-lang="http">HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 130

{"id":1,"salesAmount":10000,"paymentFee":300,"brokerageFee":600,"valueAddedFee":100,"payOutAmount":9000,"payOutDate":"2023-09-28"}</code></pre>
</div>
</div>
</div>
</div>
<div class="sect2">
<h3 id="_settlement_by_store"><a class="link" href="#_settlement_by_store">Settlement : by-store</a></h3>
<div class="sect3">
<h4 id="_settlement_by_store_http_request"><a class="link" href="#_settlement_by_store_http_request">HTTP request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code class="language-http hljs" data-lang="http">GET /api/v1/settlements/by-store/1?dateType=SALES&amp;startDate=2023-09-25&amp;endDate=2023-09-25 HTTP/1.1
Content-Type: application/json;charset=UTF-8
Host: localhost:8080</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="_settlement_by_store_http_response"><a class="link" href="#_settlement_by_store_http_response">HTTP response</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code class="language-http hljs" data-lang="http">HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 204

[{"payOutDate":"2023-09-28","depositStatus":"SCHEDULED","salesDate":"2023-09-25","serviceType":"PACKAGING","salesAmount":10000,"paymentFee":300,"brokerageFee":600,"valueAddedFee":100,"payOutAmount":9000}]</code></pre>
</div>
</div>
</div>
</div>
</div>
</div>
</div>
<div id="footer">
<div id="footer-text">

</div>
</div>
</body>
</html>