 # Advent of Code 2026 in ~~C#~~ C-

My butchered [Advent of Code 2026](https://adventofcode.com/2026) solutions, written in ~~C#~~ C-

branchless where possible, using `stackalloc`, bitmaps and bit twiddling.
Expect `unsafe` code and very dense formatting.

> `<NR>#` comment is not fully relevant to code

## Index

| Day | Status |
|---|---|
| [Day 1](#day-1) | ** |
| Day 2 | todo |
| Day 3 | todo |
| Day 4 | todo |
| [Day 5](#day-5) | ** |
| [Day 6](#day-6) | ** |
| [Day 7](#day-7) | ** |
| [Day 8](#day-8) | ** |
| [Day 9](#day-9) | ** |
| [Day 10](#day-10) | * |
| Day 11 | todo |
| Day 12 | todo |

## Running

Requires .NET 8 or newer, with `AllowUnsafeBlocks` enabled in the `.csproj`:

```xml
<PropertyGroup>
  <AllowUnsafeBlocks>true</AllowUnsafeBlocks>
</PropertyGroup>
```

All solutions use these type aliases:

```csharp
using u8 = byte;
using u16 = System.UInt16;
using u32 = System.UInt32;
using u64 = System.UInt64;
using i8 = sbyte;
using i16 = System.Int16;
using i32 = System.Int32;
using i64 = System.Int64;
using pl = nuint;
```
---

## Day 1

[Puzzle](https://adventofcode.com/2026/day/1) · Dusty Shed: find the most and least common IDs in a list of container labels.

- Part 1: count every ID, take the three most frequent, multiply them
- Part 2: same counts, take the three least frequent, multiply them

<details>
<summary>Show code</summary>

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Runtime.CompilerServices;

static class mw {
	[MethodImpl(MethodImplOptions.AggressiveInlining)]
	public static i32 b2i(bool b) => Unsafe.As<bool, u8>(ref b);
}

static unsafe class Day01 {
	[MethodImpl(MethodImplOptions.AggressiveInlining)]
	static void push(i32 *c, i32 *id, i32 vc, i32 vi) { /* keep 3 greatest counts sorted descending */
		for (i32 k =0; k <3; k++) {
			i32 m =-mw.b2i(vc >c[k]), tc =c[k], ti =id[k]; /* m =-1 if value beats k[x] */
			c[k] =vc &m |tc &~m;    vc =tc &m |vc &~m;
			/* ^branchless m ? vc : tc*/
			/* c[0,1,2] takes highest */
			id[k] =vi &m |ti &~m;   vi =ti &m |vi &~m;
			
		}
	}

	static void Main() {
		Dictionary<i32, i32> counts =new(); /* id -> occurrences */

		foreach (string line in File.ReadLines("day_1.txt")) {
			i32 v =i32.Parse(line);
			counts[v] =counts.GetValueOrDefault(v) +1;
		}
		i32 *//:
			top_c =stackalloc i32[3], 
			top_id =stackalloc i32[3],
			bot_c =stackalloc i32[3], 
			bot_id =stackalloc i32[3];
		new Span<i32>(top_c, 3).Fill(i32.MinValue);
		new Span<i32>(bot_c, 3).Fill(i32.MinValue);

		foreach (KeyValuePair<i32, i32> e in counts) {
			push(top_c, top_id, e.Value, e.Key);  /* most common */
			push(bot_c, bot_id, -e.Value, e.Key); /* negated count: least common becomes largest */
		}
		Console.WriteLine
			($"Part 1: {(i64)top_id[0] *top_id[1] *top_id[2]}\n"+
			$"Part 2: {(i64)bot_id[0] * bot_id[1] * bot_id[2]}");
	}
}
```

</details>

[↑ Back to index](#index)

---

## Day 5

[Puzzle](https://adventofcode.com/2026/day/5) · Rhythmic Factory: find every number a "fancy microwave" can reach from its buttons.

- Part 1: expand all 3-press sequences into one buffer, sort, sum the distinct values
- Part 2: breadth-first search over values up to 4 digits, tracked with a bitmap

<details>
<summary>Show code</summary>

```csharp
using System;
using System.Runtime.CompilerServices;
using System.Runtime.InteropServices.Marshalling;

unsafe readonly struct bitmap(u64 *w) {
	public bool this[u32 i] {// bitmap over a call-prov stackalloc u64
		get => (w[i >>6] >>(i32)(i &63) &1) !=0;
		set => w[i >>6] =w[i >>6] &~(1UL <<(i32)(i &63)) |mw.b2u(value) <<(i32)(i &63);
	}
}

static unsafe class mw {
	public static u64 b2u(bool x) =>*(u8 *)&x;

	static u64 rep(u64 v, u64 a, u64 b) {
		u64 s =0, p =1, dg, eq;
		u32 i;

		for (i =0; i <18; i++, p *=10) {
			dg =v /p %10;
			eq =b2u(dg ==a);
			s +=(dg +eq *b -eq *a) *b2u(p <=v |p ==1) *p;
		}
		return s;
	}

	/* octal digits read as denary (valid for v < 8^8) */
	static u64 oct(u64 v) {
		u64 s =0, p =1;
		u32 i;

		for (i =0; i <8; i++, v >>=3, p *=10) s +=(v &7) *p;

		return s;
	}

	/* x =[op, a, b, d]: compute every op, --> select by index */
	static u64 apply(u64 *x, u64 v) {
		u64 *r =stackalloc u64[6] { v *10 +x[1], v *x[1], v /x[3], rep(v, x[1], x[2]), oct(v), v /10 };

		return r[x[0]];
	}

	static void Main() {
		string[] t = "/* removed puzzle input */".Split(' ');
		u32 n =(u32)t.Length, cnt =1, lo =0, head =0, tail =1;
		u32 i, h;
		u64 *m = stackalloc u64[(i32)n *4];
		u64 *buf = stackalloc u64[(i32)(1 +n +n *n +n *n *n)];
		u64 *w = stackalloc u64[157]; /* provides for bitmap */
		u32 *q = stackalloc u32[10001]; /* part 2 for all possible outputs */
		bitmap seen = new(w);
		u64 s1 =0, s2 =0, prev =~0UL, v, r, msk;

		for (i = 0; i < n; i++) {
			string s = t[i][1..^1], u = s.TrimStart('*', '/');
			u64 * x = m + 4 * i;

			x[0] =s =="oct" ?4u :s =="bksp" ?5u :s[0] =='*' ?1u :s[0] =='/' ?2u :s.Contains("->") ?3u :0u;
			x[1] =x[0] ==3 ?(u64)(s[0] -'0') :x[0] <2 ?u64.Parse(u) :0;
			x[2] =x[0] ==3 ?(u64)(s[3] -'0') :0;
			x[3] =x[0] ==2 ?u64.Parse(u) :1;
		}

		/* part 1: expand 3 in one buffer, sort, sum uniques */
		for (u32 l =0, hi =1; l <3; l++, lo =hi, hi =cnt)
			for (u32 k =lo; k <hi; k++)
				for (i =0; i <n; i++) buf[cnt++] = apply(m +4 *i, buf[k]);

		new Span<u64>(buf, (i32)cnt).Sort();
		for (i =0; i <cnt; i++, prev =buf[i -1])
			s1 +=buf[i] *b2u(buf[i] !=prev);
		Console.WriteLine($"Part 1: {s1}");

		seen[0] =true;
		while (head < tail) /* breadth first search imp */
			for (i =0, h =head++; i <n; i++) {
				v =q[h];
				r =apply(m +4 *i, v);
				msk =0 -(9999 -r >>63);
				r =v &msk |r &~msk;
				q[tail] =(u32)r;
				tail +=(u32)b2u(!seen[(u32)r]);
				seen[(u32)r] =true;
			}

		for (i =0; i <tail; i++) s2 +=q[i]; /* acu for part 2 totals */
		Console.WriteLine($"Part 2: {s2}");
	}
}
```

</details>

[↑ Back to index](#index)

---

## Day 6

[Puzzle](https://adventofcode.com/2026/day/6) · Obscured Airfield: rebuild a tangled grid of lights from their wire connections.

- Part 1: walk the border, fill the interior from shared neighbours, take the middle light
- Part 2: orient the grid using lights 1, 2 and 3, then find light 2026 with Cramer's rule

<details>
<summary>Show code</summary>

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Runtime.CompilerServices;

static class mw {
	[MethodImpl(MethodImplOptions.AggressiveInlining)]
	public static u64 b2u(bool b) => Unsafe.As<bool, u8>(ref b);
	[MethodImpl(MethodImplOptions.AggressiveInlining)]
	public static i32 b2i(bool b) => Unsafe.As<bool, u8>(ref b);
}

unsafe readonly struct bitmap(u64* w) {
	public bool this[u32 i] {
		get => (w[i >>6] >>(i32)(i &63) &1) !=0;
		set => w[i >>6] =w[i >>6] &~(1UL <<(i32)(i &63)) |mw.b2u(value) <<(i32)(i &63);
	}
}

static unsafe class Day06 {
	/* insert v into u area; unless already present */
	[MethodImpl(MethodImplOptions.AggressiveInlining)]
	static void add_edge(i32* adj, i32* deg, i32 u, i32 v) {
		i32 row =u <<2, tmp_deg =deg[u], /* <NR># happy with this formatting */
		at =row +Math.Min(tmp_deg, 3), /* row = first slot of u; at = write slot (clamped); if v is duplicate dup =-1 */
		dup =-(mw.b2i(adj[row] ==v) |mw.b2i(adj[row +1] ==v) |mw.b2i(adj[row +2] ==v) |mw.b2i(adj[row +3] ==v));

		adj[at] =adj[at] &dup |v &~dup; deg[u] =tmp_deg +1 +dup; /* keep the old value on tmp, otherwise str v */
	}

	/* lowest slot prio */
	[MethodImpl(MethodImplOptions.AggressiveInlining)]
	static i32 next_border(i32 *slots, i32 *deg, bitmap seen) {
		i32 r =0; /* node id */
		for (i32 k =3; k >=0; k--) {
			i32 n =slots[k];
			r ^=(r ^n) &-(1 -mw.b2i(seen[(u32)n]) &mw.b2i(deg[n] <4));
		} /* take n if unseen and on the border; else r */
		return r;
	}

	/* interior node is a neighbour of a_slots and b_slots */
	[MethodImpl(MethodImplOptions.AggressiveInlining)]
	static i32 interior_node(i32 *a_slots, i32 *b_slots, bitmap seen) {
		i32 r =0; /* result node */
		for (i32 k =0; k <4; k++) {
			i32 n =a_slots[k];
			/* 1 if n is also a neighbour of b */
			i32 in_b =mw.b2i(n ==b_slots[0]) |mw.b2i(n ==b_slots[1]) |mw.b2i(n ==b_slots[2]) |mw.b2i(n ==b_slots[3]);
			r |=n &-(in_b &1 -mw.b2i(seen[(u32)n])); /* keeping n if shared + unseen */
		}
		return r;
	}

	static void Main() {
		/* parse node nums -> ids */
		Dictionary<i32, i32> ids = new(); /* node number -> id */
		List<i32> edge_list = new(); /* (a,b) pairs */
		i32 get_id(i32 v) => ids.TryGetValue(v, out i32 i) ? i : ids[v] =ids.Count;

		foreach (string line in File.ReadLines("day_6.txt")) {
			i32[] n =Array.ConvertAll(line.Split('-', ','), i32.Parse);
			i32 src =get_id(n[0]);
			for (i32 k =1; k <n.Length; k++) {
				edge_list.Add(src);
				edge_list.Add(get_id(n[k]));
			} /* 1 edge / target */
		}

		i32[] names =new i32[ids.Count]; /* id -> node number */
		foreach (KeyValuePair<i32,i32> entry in ids) names[entry.Value] =entry.Key; /* invert */
		/* <NR># probs should just use var atp*/

		i32 //:
			node_count = names.Length,
			p_node_count = node_count +1,
			side =(i32)Math.Round(Math.Sqrt(node_count)),
			last = side -1;
		i32 *//:
			adj =stackalloc i32[p_node_count *4],
			deg =stackalloc i32[p_node_count],
			pos = stackalloc i32[p_node_count],
			grid = stackalloc i32[node_count];
		u64 *bm =stackalloc u64[node_count +64 >>6]; /* bitmap call-prov */
		bitmap seen = new(bm);
		new Span<i32>(adj, p_node_count *4).Fill(node_count); /* every slot init as senti */
		deg[node_count] =4;
		seen[(u32)node_count] =true;

		for (i32 i =0; i <edge_list.Count; i++) /* gonna 2 line this smth*/
			add_edge(adj, deg, edge_list[i], edge_list[i ^1]); /* i^1 is pair partner */

		i32 cur = 0;
		/* border walk */
		for (i32 i =node_count -1; i >=0; i--)
			cur ^=(cur ^i) &-mw.b2i(deg[i] ==2); /* find lowest node with a corner */
		i32 cell =0, dx =0, dy =-1; /* first corner turns to (1,0) */

		for (i32 step =0; step <4 *last; step++) { /* border side x side grid has 4*(side-1) nodes */
			grid[cell] =cur; pos[cur] =cell;
			   seen[(u32)cur] =true;

			   i32 turn =-mw.b2i(deg[cur] ==2), tmp_dx = dx; /* turn =-1 on corner; old_dx for the swap */
			   dx =dx &~turn |-dy &turn;
			   dy =dy &~turn |tmp_dx &turn; /* (dx,dy) =(-dy,dx) : left turn */
			   cell +=dy *side +dx; cur =next_border(adj +(cur <<2), deg, seen); /* move cursor cell + get border node */
		}
		/* left and below always placed */
		for (i32 y =1; y <last; y++) for (i32 x = 1; x <last; x++) {
			i32 q =y *side +x;
			/* node =unseen neighbour of -x and -y */
			i32 node =interior_node(adj +(grid[q -1] <<2), adj +(grid[q -side] <<2), seen);
			grid[q] =node; pos[node] =q;
			seen[(u32)node] =true;
		}

		/* convert node position in the reconstructed grid */
		i32 cell_1 =pos[ids[1]], cell_2 =pos[ids[2]], cell_3 =pos[ids[3]], cell_q =pos[ids[2026]];
		i32 //: /* <NR># 𓆉 <- turtle says "funky formating" */
			u_x =cell_2 %side -cell_1 %side, u_y =cell_2 /side -cell_1 /side, /* 1 -> 2 */ // GVAs
			v_x =cell_3 %side -cell_1 %side, v_y =cell_3 /side -cell_1 /side, /* 1 -> 3 */
			w_x =cell_q %side -cell_1 %side, w_y =cell_q /side -cell_1 /side, /* 1 -> target */
			det =u_x *v_y -u_y *v_x, /* 2x2 determinant of (u, v) */
			n_u =w_x *v_y -w_y *v_x, n_v =u_x *w_y -u_y *w_x; /* k_u = n_u/val, k_v = n_v/val */
			/* <NR># cramer's rule https://en.wikipedia.org/wiki/Cramer%27s_rule */
		/* <NR># this is some good stuff */

		Console.WriteLine //:
			($"day_6\nPart 1 : {names[grid[last /2 *side +last /2]]}" +
			$"\nPart 2 : {Math.Round(47 +(-18 *n_u +9 *n_v) /(float)det)},{Math.Round(30 +(29 *n_u +5 *n_v) /(float)det)}");
		/* Q1 + (n_u*(Q2-Q1) + n_v*(Q3-Q1)) / val */
	}
}
```

</details>

[↑ Back to index](#index)

---

## Day 7

[Puzzle](https://adventofcode.com/2026/day/7) · Emergency Backup Shovel: work out where the shovel and the buried X are from a pile of location instructions.

- Part 1: resolve every named location from at, offset and between lines, then read the position of SHOVEL

- Part 2: same resolved map, read the position of X, which can only be found by solving instructions backwards

<details>
<summary>Show code</summary>
	
```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Runtime.CompilerServices;
using System.Runtime.InteropServices;

static class mw {
	[MethodImpl(MethodImplOptions.AggressiveInlining)]
	public static u64 b2u(bool b) => Unsafe.As<bool, u8>(ref b);
	[MethodImpl(MethodImplOptions.AggressiveInlining)]
	public static i32 b2i(bool b) => Unsafe.As<bool, u8>(ref b);
}

unsafe readonly struct bitmap(u64 *w) {
	public bool this[u32 i] {
		get => (w[i >>6] >>(i32)(i &63) &1) !=0;
		set => w[i >>6] =w[i >>6] &~(1UL <<(i32)(i &63)) |mw.b2u(value) <<(i32)(i &63);
	}
}

static unsafe class Day07 {
	static i32 *par;
	static i64 *px, py, rx, ry;
	static bitmap known; /* offset to parent */

	static i32 find(i32 i, out i64 ox, out i64 oy) { /* root + summed offset of i relative to root */
		for (ox =oy =0; par[i] !=i; i =par[i]) { ox +=px[i]; oy +=py[i]; }
		return i;
	}

	static void Main() {
		string[][] T =Array.ConvertAll(File.ReadAllLines("day_7.txt"), l => l.Split(' '));
		Dictionary<string, i32> ids =new(); /* name -> id */
		i32 get_id(string s) => ids.TryGetValue(s, out i32 i) ? i : ids[s] =ids.Count;

		foreach (string[] t in T) foreach (string s in t) if (char.IsUpper(s[0])) get_id(s); /* gets names*/
		i32 n =ids.Count, L =T.Length, R =0, m =0;
		i32 *//:
			p_ =stackalloc i32[n],
			col =stackalloc i32[n], /* root -> column, column -> root */
			root =stackalloc i32[n +1],
			ru =stackalloc i32[3 *L], /* (Z,X,Y) = pivot columns */
			piv =stackalloc i32[L +1];
		i64 *//:
			px_ =stackalloc i64[n],
			py_ =stackalloc i64[n],
			rx_ =stackalloc i64[n],
			ry_ =stackalloc i64[n];
		u64 *bm =stackalloc u64[n +64 >>6];

		par =p_;
		px =px_;
		py =py_;
		rx =rx_;
		ry =ry_;
		known =new(bm);

		for (i32 i = 0; i < n; i++) {
			par[i] =i;
			col[i] =-1;
		}
		/* offset lines link names (Y =X +d); between is kept */
		foreach (string[] t in T) {
			if (t[2] =="at") continue;

			if (t[2] == "between") {
				ru[3 *R]    =ids[t[0]];
				ru[3 *R +1] =ids[t[3]];
				ru[3 *R +2] =ids[t[5]];
				R++;
				continue;
			}
			string[] c =t[2].Split(',');
			i32 //:
				a =find(ids[t[0]], out i64 yx, out i64 yy),
				b =find(ids[t[4]], out i64 xx, out i64 xy);

			i64 k =-(i64)mw.b2u(a !=b); /* write 0 over a root 0 offset */
			par[a] =b;
			px[a] =xx +i64.Parse(c[0]) -yx &k;
			py[a] =xy +i64.Parse(c[1]) -yy &k;
		}
		foreach (string[] t in T) {	/* absolute lines pin a group, first wins */
			if (t[2] !="at") continue;

			string[] c =t[3].Split(',');
			i32 r =find(ids[t[0]], out i64 ox, out i64 oy);
			i64 k =-(i64)mw.b2u(!known[(u32)r]);
			rx[r] =i64.Parse(c[0]) -ox &k |rx[r] &~k;
			ry[r] =i64.Parse(c[1]) -oy &k |ry[r] &~k;
			known[(u32)r] =true;
		}
		/* <NR># V https://en.wikipedia.org/wiki/Gaussian_elimination */
		for (i32 j =0; j <3 *R; j++) { /* every between is 2Z -X -Y =0 on unpinned roots */
			i32 //:
				r =find(ru[j], out _, out _),
				nw =mw.b2i(!known[(u32)r]) &mw.b2i(col[r] <0),
				k =-nw;
			root[m] =r;
			col[r] =m &k |col[r] &~k;
			m +=nw; /* root[m] is overwritten till a new column is taken */
		}
		i32 W =m +3, rank =0; /* dump column for pinned roots */

		float *M =(float *)NativeMemory.AllocZeroed((pl)((i64)R *W), 4); /* R*W floats are lit too big for stack ;-; */
		for (i32 j =0; j <R; j++) for (i32 k =0; k <3; k++) {
				i32 //:
					r =find(ru[3 *j +k], out i64 ox, out i64 oy),
					kn =mw.b2i(known[(u32)r]);
				float w =2 -3 *mw.b2i(k >0); /* 2Z -X -Y */
				M[j *W +(m +2 &-kn |col[r] &kn -1)] +=w; /* pinned roots go to the dump column */
				M[j *W +m]    -=w *(ox +rx[r]);
				M[j *W +m +1] -=w *(oy +ry[r]); /* rx,ry are 0 till pinned */
			}
		for (i32 c =0; c <m && rank <R; c++) { /* <NR># this section is kinda uhehheheh*/
			i32 best =rank;
			for (i32 r =rank +1; r <R; r++)
				best =Math.Abs(M[r *W +c]) >Math.Abs(M[best *W +c]) ?r :best;
			if (Math.Abs(M[best *W +c]) <1e-9) continue;

			for (i32 k =0; k <W; k++)
				(M[rank *W +k], M[best *W +k]) =(M[best *W +k], M[rank *W +k]);
			float pv =M[rank *W +c];

			for (i32 k =0; k <W; k++) M[rank *W +k] /=pv;

			for (i32 r =0; r <R; r++) {
				float f =M[r *W +c] *(1 -mw.b2i(r ==rank));

				for (i32 k =0; k <W; k++)
					M[r *W +k] -=f *M[rank *W +k];
			}
			piv[rank++] =c;
		}
		for (i32 r =0; r <rank; r++) {
			float other =0; /* leftover free variables here */
			for (i32 k =0; k <m; k++) other +=Math.Abs(M[r *W +k]) *mw.b2i(k !=piv[r]);
			i32 //:
				yipi =mw.b2i(other <1e-9), /* <NR># Yipppieess */
				rt =root[piv[r]]; i64 k2 =-yipi;
			rx[rt] =(i64)Math.Round(M[r *W +m]) &k2 |rx[rt] &~k2;
			ry[rt] =(i64)Math.Round(M[r *W +m +1]) &k2 |ry[rt] &~k2;
			known[(u32)rt] =known[(u32)rt] |(yipi !=0); /* determined if no free variable */
		}
		NativeMemory.Free(M); /* <NR># Pointers, Assembly, Manage you memory with Malloc and freeeeeee ♫♫♫ */

		string pos(string name) {
			i32 r =find(ids[name], out i64 ox, out i64 oy);
			return $"{rx[r] +ox},{ry[r] +oy}";
		}
		Console.WriteLine
			($"Part 1: {pos("SHOVEL")}\n"+
			$"Part 2: {pos("X")}");
	}
}
```
</details>

[↑ Back to index](#index)

---

## Day 8

[Puzzle](https://adventofcode.com/2026/day/8) · Word Pass: generate a mountain pass password from a short seed that is stretched into a huge string.

- Part 1: read a length of password from a repeated seed, at a start and length given.

- Part 2: same password, but the password start is increased by 100000000000000, which is WAYY to big to simply build the string out.

<details>
<summary>Show code</summary>
	
```csharp
using System;
using System.IO;
using System.Runtime.CompilerServices;

static unsafe class Day08 {
	/* letter at 0-based position p: walk back through the step that wrote it until p lands inside the seed */

	/* hardcoded puzzle inputs */
	const string seed =/* Seed for puzzel*/;	/* <NR># dont include puzzle inputs in github */
	const i32 plen = /* length for puzzle pword */, start = /* start index for pword*/;
	const i64 shift =100000000000000;
	static char at(i64 p) {
		i32 sl =seed.Length; /* seed.Length can only be calculated at runtime ;-; */

		while (p >=sl) {
			i64 t =p -sl, n =(i64)((Math.Sqrt(8.0 *t +1) -1) /2); /* n(n+1)/2 <= t: first guess */
			while (n *(n +1) /2 <=t) n++; /* smallest n with sl +n(n+1)/2 >p, i.e. the step that wrote p */
			while (n >1 && (n -1) *n /2 >t) n--;
			p =2 *n -2 -(t -(n -1) *n /2); /* offset i in step n reads letter 2n-2-i */
		}
		return seed[(i32)p];
	}


	static void Main() {
		Span<char> //:
			part_1 =stackalloc char[plen],
			part_2 =stackalloc char[plen];

		for (i32 i =0; i <plen; i++) {
			part_1[i] =at(start -1 +i);
			part_2[i] =at(shift +start -1 +i);
		}
		Console.WriteLine
			($"Part 1: {new string(part_1)}\n"+
			$"Part 2: {new string(part_2)}");
	}
}
```

</details>

[↑ Back to index](#index)

---

## Day 9

[Puzzle](https://adventofcode.com/2026/day/9) · Peaceful Parlor: repair a damaged soft serve mainboard by working out the shape of each broken trace, then price the print job.

- Part 1: deduce every damaged trace that can only be one shape, then total the position-weighted print times of the traces known so far
- Part 2: every trace must join into a single closed loop, so every damaged trace gets a shape, then total the print time of the whole board

<details>
<summary>Show code</summary>

```csharp
using System;
using System.IO;
using System.Runtime.CompilerServices;

static class mw {
	[MethodImpl(MethodImplOptions.AggressiveInlining)]
	public static i32 b2i(bool b) => Unsafe.As<bool, u8>(ref b);
	[MethodImpl(MethodImplOptions.AggressiveInlining)]
	public static u64 b2u(bool b) => Unsafe.As<bool, u8>(ref b);
	[MethodImpl(MethodImplOptions.AggressiveInlining)]
	public static i32 pc(i32 v) { v -=v >>1 &0x5; v =(v &0x3) +(v >>2 &0b11);
		return v; }	/* popcount of a 4 bit mask & pair sums */
} /* <NR># could make this a one liner but cba with this anymore */

unsafe readonly struct bitmap(u64 *w) {
	public bool this[u32 i] {
		get => (w[i >>6] >>(i32)(i &63) &1) !=0;
		set => w[i >>6] =w[i >>6] &~(1UL <<(i32)(i &63)) |mw.b2u(value) <<(i32)(i &63);
	}
}

static unsafe class Day09 {
	static i32 w, h, N, yes, ec, oc, qc;
	static i8[] s; static i32[] deg, other, et, oi, ov, q, en; /* edge id / (cell, dir), -1 OOB */
	static bitmap wall, inQ;

	/* bitmask U=1 D=2 L=4 R=8, 0 damaged, 16 obstruction */
	static i64 part1(string[] f) {
		i32 W =w +2, changed =1;
		i64 sum =0;

		Span<u8> g = stackalloc u8[(h + 2) * W];
		u8 *lut =stackalloc u8[128];
		i32 *//:
			off =stackalloc i32[4] { -W, W, -1, 1 },
			opp =stackalloc i32[4] { 2, 1, 8, 4 },
			cost =stackalloc i32[16];

		g.Fill(16);
		lut['.'] =0; lut['#'] =16; lut['|'] =3; lut['-'] =12; lut['F'] =10; lut['7'] =6; lut['L'] =9; lut['J'] =5;
		cost[3] =2; cost[12] =3; cost[10] =5; cost[6] =7; cost[9] =11; cost[5] =13;
		for (i32 y =0; y <h; y++) for (i32 x =0; x <w; x++) g[(y +1) *W +x +1] =lut[f[y][x]];

		while (changed !=0) {
			changed =0;
			for (i32 y =1; y <=h; y++) for (i32 x =1; x <=w; x++) {
				i32 i =y *W +x, pm =0, fm =0;
				if (g[i] !=0) continue; /* only damaged tiles can change */
				for (i32 d =0; d <4; d++) {
					i32 nv =g[i +off[d]], bit =1 <<d;
					i32 fo =mw.b2i((nv &15 &opp[d]) !=0) &mw.b2i(nv <16);
					fm |=bit &-fo;
					pm |=bit &-(fo |mw.b2i(nv ==0));
				}
				i32 m =pm &-mw.b2i(mw.pc(pm) ==2) |fm &-mw.b2i(mw.pc(fm) ==2);
				g[i] |=(u8)m;
				changed |=mw.b2i(m !=0);
			}
		}
		for (i32 y =0; y <h; y++) for (i32 x =0; x <w; x++) sum +=cost[g[(y +1) *W +x +1] &15] *(1L +y +1000L *x);
		return sum;
	}

	static void push(i32 c) { if (!inQ[(u32)c]) { inQ[(u32)c] =true; q[qc++] =c; } }

	static bool set(i32 e, i32 v) {
		if (s[e] ==v) return true;
		if (s[e] !=-1) return false;
		s[e] =(i8)v; et[ec++] =e;
		i32 a =e >>1, b =a +((e &1) ==0 ?1 :w);
		if (v ==0) { push(a); push(b); return true; }
		yes++;
		if ((++deg[a] >2) | (++deg[b] >2)) return false;
		i32 ea =other[a], eb =other[b];
		if (ea ==b) { if (yes !=N) return false; } /* only the final edge can close it */
		else {
			oi[oc] =ea; ov[oc++] =other[ea]; oi[oc] =eb; ov[oc++] =other[eb];
			other[ea] =eb; other[eb] =ea; push(ea); push(eb);
		}
		push(a); push(b);
		return true;
	}

	static void undo(i32 me, i32 mo) {
		while (ec >me) {
			i32 e =et[--ec], a =e >>1, b =a +((e &1) ==0 ?1 :w);
			if (s[e] ==1) { deg[a]--; deg[b]--; yes--; }
			s[e] =-1;
		}
		while (oc >mo) { oc--; other[oi[oc]] =ov[oc]; }
	}

	static void drain() { while (qc >0) inQ[(u32)q[--qc]] =false; }

	static bool propagate() {
		while (qc >0) {
			i32 v =q[--qc], c1 =0, cu =0, v4 =v <<2;
			inQ[(u32)v] =false;
			if (wall[(u32)v]) continue;
			for (i32 d =0; d <4; d++) { i32 e =en[v4 +d]; if (e <0) continue; c1 +=mw.b2i(s[e] ==1); cu +=mw.b2i(s[e] <0); }
			bool ok =c1 <=2 & c1 +cu >=2;
			if (ok & (c1 ==2 | c1 +cu ==2))
				for (i32 d =0; d <4 & ok; d++) { i32 e =en[v4 +d]; if (e >=0 && s[e] <0) ok =set(e, c1 ==2 ?0 :1); }
			else if (ok & c1 ==1 & yes +1 <N) { /* joining v to the path */
				i32 u0 =other[v];
				for (i32 d =0; d <4 & ok; d++) {
					i32 e =en[v4 +d]; if (e <0 || s[e] >=0) continue;
					i32 a =e >>1, nb =a ==v ?a +((e &1) ==0 ?1 :w) :a;
					if (nb ==u0) ok =set(e, 0);
				}
			}
			if (!ok) { drain(); return false; }
		}
		return true;
	}

	static bool go(i32 e, i32 v) {
		if (set(e, v) && propagate()) return true;
		drain();
		return false;
	}

	static i32 choose() {
		i32 any =-1;
		for (i32 v =0; v <w *h; v++) {
			if (wall[(u32)v] || deg[v] >=2) continue;
			for (i32 d =0; d <4; d++) {
				i32 e =en[v <<2 |d]; if (e <0 || s[e] >=0) continue;
				if (deg[v] ==1) return e;
				any =any <0 ?e :any; break;
			}
		}
		return any;
	}

	static bool dfs(i32 cap) { /* <NR># used to have a recursive search here instead, which was kinda better */
		i32[] fe =new i32[cap], fm =new i32[cap], fo =new i32[cap], fp =new i32[cap];
		i32 sp =0;
		bool fwd =true;

		for (;;) {
			if (fwd) {
				i32 pick =choose();
				if (pick >=0) { fe[sp] =pick; fm[sp] =ec; fo[sp] =oc; fp[sp++] =0; }
				else if (yes ==N) return true;
			}
			for (;;) { /* undo top frame and try its next value */
				if (sp ==0) return false;
				i32 t =sp -1;
				undo(fm[t], fo[t]);
				if (fp[t] ==2) { sp--; continue; }
				fwd =go(fe[t], 1 -fp[t]++); /* tries 1, then 0 */
				break;
			}
		}
	}

	static void Main() {
		string[] f =Array.FindAll(File.ReadAllLines("day_9.txt"), l => l.Length >0);
		h =f.Length; w =f[0].Length;
		i32 V =w *h, E =2 *V;
		i64 p1 =part1(f), p2 =0;
		u64 *wm =stackalloc u64[V +64 >>6], qm =stackalloc u64[V +64 >>6];
		wall =new(wm); inQ =new(qm);

		s =new i8[E]; Array.Fill<i8>(s, -1);
		deg =new i32[V]; other =new i32[V]; q =new i32[V]; en =new i32[V *4];
		et =new i32[E]; oi =new i32[2 *E +4]; ov =new i32[2 *E +4];
		i32[] msk =new i32[128], cost =new i32[16];
		msk['|'] =3; msk['-'] =12; msk['F'] =10; msk['7'] =6; msk['L'] =9; msk['J'] =5;
		cost[3] =2; cost[12] =3; cost[10] =5; cost[6] =7; cost[9] =11; cost[5] =13;

		for (i32 v =0; v <V; v++) { /* 2v is v_right, 2v+1 is v_down */
			i32 x =v %w, y =v /w; /* <NR># basicaly a wfc edge table*/
			en[v *4] =y >0 ?2 *(v -w) +1 :-1;
			en[v *4 +1] =y <h -1 ?2 *v +1 :-1;
			en[v *4 +2] =x >0 ?2 *(v -1) :-1;
			en[v *4 +3] =x <w -1 ?2 *v :-1;
			other[v] =v;
			wall[(u32)v] =f[y][x] =='#';
			N +=mw.b2i(!wall[(u32)v]);
		}
		for (i32 v =0; v <V; v++) {
			char ch =f[v /w][v %w];
			if (ch =='.') continue;
			for (i32 d =0; d <4; d++) {
				i32 e =en[v *4 +d], want =wall[(u32)v] ?0 :msk[ch] >>d &1;
				if (e < 0) {
					if (want ==1) return;
					continue;
				}
				if (!set(e, want))return;
			}
		}
		for (i32 v =0; v <V; v++) push(v);
		if (!propagate() || !dfs(E +1)) return;

		for (i32 v =0; v <V; v++) {
			if (wall[(u32)v]) continue;
			i32 m =0;
			for (i32 d =0; d <4; d++) { i32 e =en[v *4 +d]; m |=mw.b2i(e >=0 && s[e] ==1) <<d; }
			p2 +=cost[m] *(1L +v /w +1000L *(v %w));
		}
		Console.WriteLine($"Part 1: {p1}\nPart 2: {p2}");
	}
}
```

</details>

[↑ Back to index](#index)

---

## Day 10

[Puzzle](https://adventofcode.com/2026/day/10) · Icy Expanse: guide the robots in each frozen region onto separate shelters using as few move instructions as possible.

- Part 1: for each region, find the fewest instructions to put every robot on its own shelter, then multiply the region totals together
- Part 2: for each region, find the fewest instructions to put every robot on its own shelter, but each instruction effects all robots of a region, then multiply the region totals together

<details>
<summary>Show code</summary>

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Runtime.CompilerServices;

using u128 = System.UInt128;

static class mw {
	[MethodImpl(MethodImplOptions.AggressiveInlining)]
	public static i32 b2i(bool b) => Unsafe.As<bool, u8>(ref b);
}

static unsafe class Day10 {
	const i64 INF =1L <<40;

	/* cheapest way to put every robot on its own shelter: BFS distances, then min cost assignment */
	static i64 solve(List<string> g) {
		i32 h =g.Count, w =g[0].Length, hw =h *w, n =0, m =0;
		i32 *//:
			rb =stackalloc i32[hw], sh =stackalloc i32[hw], /* robot / shelter cells */
			d =stackalloc i32[hw], qu =stackalloc i32[hw +1],
			off =stackalloc i32[4] { -w, w, -1, 1 };

		for (i32 p =0; p <hw; p++) {
			char c =g[p /w][p %w];
			rb[n] =p; n +=mw.b2i(c =='@');
			sh[m] =p; m +=mw.b2i(c =='S');
		}
		if (n >m) return INF; /* more robots than shelters */
		/* <NR># this is some evil shit, i was tryna figure out for a while why i was getting stupid values */

		i32 M =m +1;
		i64 *//:
			a =stackalloc i64[(n +1) *M],
			u =stackalloc i64[n +1],
			v =stackalloc i64[M],
			mv =stackalloc i64[M]; /* mv =minv */
		i32 *//:
			pp =stackalloc i32[M],
			way =stackalloc i32[M];
		bool *used =stackalloc bool[M];

		for (i32 i =0; i <n; i++) { /* BFS from robot i */
			i32 head =0, tail =1;
			new Span<i32>(d, hw).Fill(-1);
			d[rb[i]] =0; qu[0] =rb[i];
			while (head <tail) {
				i32 p =qu[head++], x =p %w, y =p /w;
				for (i32 k =0; k <4; k++) {
					i32 nx =x +(k >>1 &1) *(2 *(k &1) -1), ny =y +(~k >>1 &1) *(2 *(k &1) -1); /* U D L R */
					i32 ok =mw.b2i((u32)nx <(u32)w & (u32)ny <(u32)h), np =ok !=0 ?p +off[k] :p; /* out of bounds */
					i32 push =ok &mw.b2i(g[np /w][np %w] !='#') &mw.b2i(d[np] <0);
					qu[tail] =np; d[np] =push !=0 ?d[p] +1 :d[np]; tail +=push;
				}
			}
			for (i32 j =0; j <m; j++) a[(i +1) *M +j +1] =d[sh[j]] <0 ?INF :d[sh[j]];
		}

		for (i32 i =1; i <=n; i++) { /* hungarian algorithm */
			i32 j0 =0, j1; /* <NR># pretty sure it was MWA that showed me this*/
			pp[0] =i;
			for (i32 j =0; j <=m; j++) { mv[j] =INF; used[j] =false; }
			do {
				used[j0] =true;
				i32 i0 =pp[j0]; i64 delta =INF; j1 =0;
				for (i32 j =1; j <=m; j++) {
					if (used[j]) continue;
					i64 cur =a[i0 *M +j] -u[i0] -v[j];
					i32 lt =mw.b2i(cur <mv[j]);
					mv[j] =lt !=0 ?cur :mv[j]; way[j] =lt !=0 ?j0 :way[j];
					i32 bt =mw.b2i(mv[j] <delta);
					delta =bt !=0 ?mv[j] :delta; j1 =bt !=0 ?j :j1;
				}
				for (i32 j =0; j <=m; j++) {
					i32 us =mw.b2i(used[j]);
					u[pp[j]] +=delta *us; v[j] -=delta *us; mv[j] -=delta *(1 -us);
				}
				j0 =j1;
			} while (pp[j0] !=0);
			do { j1 =way[j0]; pp[j0] =pp[j1]; j0 =j1; } while (j0 !=0);
		}

		i64 sum =0;
		for (i32 j =1; j <=m; j++) sum +=a[pp[j] *M +j] *mw.b2i(pp[j] !=0);
		return sum;
	}

	static void Main() {
		List<string> g =new();
		u128 prod =1;

		foreach (string line in File.ReadAllLines("day_10.txt").Append("")) { /* trailing blank flushes the last region */
			if (line.Length >0) {
				g.Add(line);
				continue;
			}
			if (g.Count ==0) continue;
			prod *=(u64)solve(g);
			g.Clear();
		}
		Console.WriteLine($"Part 1: {prod}");
	}
}

```

</details>

[↑ Back to index](#index)
