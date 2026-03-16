<script>
	import { resolve } from '$app/paths';
</script>

<header>
	<div>
		<a href={resolve('/')}>
			<button>home</button>
		</a>
		<a href={resolve('/archive')}>
			<button>archive</button>
		</a>
	</div>
</header>
