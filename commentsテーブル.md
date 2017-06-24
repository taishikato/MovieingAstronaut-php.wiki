**`comments`テーブル**

カラム名|型|
|----|---|
|id  | |
|content||
|movie_id||
|user_id||
|created| datetime |
|modified| datetime |

--
-- テーブルの構造 `comments`
--
```
CREATE TABLE `comments` (
  `id` int(11) NOT NULL,
  `content` varchar(255) COLLATE utf8_unicode_ci NOT NULL,
  `movie_id` varchar(20) COLLATE utf8_unicode_ci NOT NULL,
  `user_id` int(11) NOT NULL,
  `created` datetime NOT NULL,
  `modified` datetime NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;
```

--
-- Indexes for dumped tables
--

--
-- Indexes for table `comments`
--
```
ALTER TABLE `comments`
  ADD PRIMARY KEY (`id`);
```

--
-- AUTO_INCREMENT for dumped tables
--

--
-- AUTO_INCREMENT for table `comments`
--
```
ALTER TABLE `comments`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT;
```