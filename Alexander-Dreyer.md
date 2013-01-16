# 'Missing' (?) commits for Author: 'Alexander Dreyer' 
<table>
<tr><td>2012-06-20 14:04:14 +0200</td><td>new: pyobject can be converted to newstruct, if defined</td><td>50df1a8f29f095fab744f5c38ca59bca70cf971e</td></tr>
<tr><td>2012-06-20 16:52:10 +0200</td><td>new: newstruct_desc can be utilized by non-newstruc custom types</td><td>235f92630e10e831339c8eb6f24370f4bdbfc2cb</td></tr>
<tr><td>2012-06-20 17:16:31 +0200</td><td>chg: disclosuring fewer of newstruct</td><td>d874baf1d39bee28e167ca4c3b3267a280daf8e1</td></tr>
<tr><td>2012-06-21 23:00:24 +0200</td><td>fix: pyobject falls back to newstruct operations</td><td>74cf01c9223ee2e469744aa1743fe70b64fd4d77</td></tr>
<tr><td>2012-06-21 23:21:06 +0200</td><td>fix: pyobject handles ternary operations acordingly</td><td>5460821b2eea66f6a723fa0fff240a500e500c8e</td></tr>
<tr><td>2012-06-26 15:49:41 +0200</td><td>fix: empty lists to pyobject</td><td>9c63f73a9b0cfb24bce6eae3fae060f736b1eead</td></tr>
<tr><td>2012-06-27 10:40:31 +0200</td><td>chg: encapsulating newstruct's overloaded '=' and use in pyobject</td><td>9de283c991b2dbe4ced9fc9fe0d90a322a593046</td></tr>
<tr><td>2012-06-27 15:11:05 +0200</td><td>new: convert pyobject <-> intvec</td><td>739a4d7f158284e0102d180c8775f6046b831349</td></tr>
<tr><td>2012-06-28 10:56:36 +0200</td><td>fix: newstruct's string operator may be overloaded</td><td>52c3ec694c192fca49d4ed16e5a97eb138656e92</td></tr>
<tr><td>2012-08-04 21:53:32 +0200</td><td>fix: apply LDFLAGS fixes from svn#13210/git#b1dfafe to cygwin-specific flags (Sage's trac #12089; reported by Jean-Pierre Flori)</td><td>7902222c6e73d452b3d75576bd9bc0140f5e827a</td></tr>
<tr><td>2012-08-13 17:58:09 +0200</td><td>Improved interface</td><td>29e24aa29dbd3c9e7072706c6a341bdb3bc58747</td></tr>
<tr><td>2012-08-14 15:35:17 +0200</td><td>Introducing blackbox type "shared"</td><td>d2a7b1a3d0ed083e8ee8c4612569aad5d9eec144</td></tr>
<tr><td>2012-08-23 22:09:11 +0200</td><td>fix: got contexts, backreferences of indices, etc. right</td><td>1b6cb833625b1be8059456528a601884fbabc378</td></tr>
<tr><td>2012-08-30 23:20:14 +0200</td><td>chg: simplified indexed type</td><td>175a99bf7dbb5d46010336d9b090fb90a453da77</td></tr>
<tr><td>2012-09-05 00:18:42 +0200</td><td>Testing and documentation</td><td>5a0fb5b2e500c5eba17e376cf3cc60526f5d09d1</td></tr>
<tr><td>2012-09-05 00:51:04 +0200</td><td>chg static linking countedref module</td><td>add637dde46d887ae702cc610738aa54c6e34a09</td></tr>
<tr><td>2012-09-05 15:25:07 +0200</td><td>Added serialization</td><td>0e1cfb71787e858e5b25352ee101c1b9244c9ff4</td></tr>
<tr><td>2012-09-10 23:15:38 +0200</td><td>Making autoloading of 'reference' and 'shared' customizable new Added configure option chg Explained more generic CountedRef::is_ref(leftv)</td><td>dadb843f0a7e1137d324d06f15c7df9871b1583b</td></tr>
<tr><td>2012-09-26 12:44:47 +0200</td><td>Adding polybori.lib</td><td>4ef7f1fc3fec5d100c149e2f796b9ef14b4ce9db</td></tr>
<tr><td>2012-09-27 13:10:30 +0200</td><td>More extensive OVERVIEW section in polybori.lib's docu</td><td>5162e5e30bdef9850502258cc630c00791b9faea</td></tr>
<tr><td>2012-09-27 14:20:39 +0200</td><td>Cared for overfull boxes</td><td>804d7cfb4912eeb746ed947e0f0c865e464b323f</td></tr>
<tr><td>2012-10-19 13:50:42 +0200</td><td>fixing unsupported texinfo constructs in LIB header</td><td>01ef221c5e228a67ba385fb01ee5ad5b45b27c9f</td></tr>
<tr><td>2012-11-27 13:26:56 +0100</td><td>Avoid multiple initialization of 'shared' and 'reference' when loading via system("shared"|"reference")</td><td>055ba16f4bcf64a45f279e83513abb8192289ec4</td></tr>
<tr><td>2012-12-06 14:46:43 +0100</td><td>pyobject.so now autoloaded when needed</td><td>27494c630fc586fb1c2d449f22b1bdcdb4542f1a</td></tr>
<tr><td>2012-12-06 15:52:36 +0100</td><td>Simplified compile-time cases for pyobject embed xor load</td><td>4187f4421b807a7c12b39793b564da3d995d8468</td></tr>
<tr><td>2012-12-11 14:50:20 +0100</td><td>Introducing system("pyobject") to ensure pyobject functionality</td><td>c87618c594e3a22506f8497a3fdcadbd3a75c89a</td></tr>
<tr><td>2012-12-11 15:25:57 +0100</td><td>Using blackbox-functionality to check whther type was already loaded</td><td>622a480dfa5dddc2a6de00c1504c8027af11780a</td></tr>
<tr><td>2012-12-13 00:07:24 +0100</td><td>using LIB("pyobject.so"); instead of system("pyobject");</td><td>3a5e4f88bb35902568ae8ab8e3de6103e0079ab6</td></tr>
<tr><td>2012-12-14 10:55:38 +0100</td><td>fix: reloading of modules (multiply calling LIB("file.so")) is ignored add: dynl_check_opened newly introduced</td><td>ed6ad592f501e046e49c21b3f5af4f322ed1702b</td></tr>
</table>
