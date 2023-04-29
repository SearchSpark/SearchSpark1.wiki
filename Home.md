			transform: translateY(-50%) scale(1.2);
		}
		.ad-left {
			left: 0;
		}
		.ad-right {
			right: 0;
		}
		#footer {
			display: flex;
			align-items: center;
			justify-content: center;
			font-size: 18px;
			height: 50px;
			background-color: rgba(255,255,255,0.1);
			position: fixed;
			bottom: 0;
			width: 100%;
		}
	</style>
</head>
<body>
	<div class="container">
		<div id="logo">SearchSpark</div>
		<div id="search-container">
			<form action="https://www.google.com/search" method="GET" target="_blank">
				<input type="text" name="q" id="search" placeholder="Search...">
				<button type="submit">Search</button>
			</form>
		</div>
		<div class="examples">
			<div class="example">Tiere</div>
			<div class="example">Schweine</div>
			<div class="example">Vögel</div>
			<div class="example">iPhone 13</div>
			<div class="example">Sport</div>
			<div class="example">Reisen</div>
			<div class="example">Kochen</div>
			<div class="example">Musik</div>
		</div>
		<div class="ads">
			<a href="https://www.chatgpt.com" target="_blank" class="ad ad-left">ChatGPT</a>

