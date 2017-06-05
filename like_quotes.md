**`like_quotes`テーブル**

カラム名|型|
|----|---|
|id  | |
|quote_id||
|user_id| |
|movie_id||
|title||
|created| datetime |
|modified| datetime |


--
-- テーブルの構造 `like_quotes`
--
```
CREATE TABLE `like_quotes` (
  `id` int(11) NOT NULL,
  `quote_id` int(11) NOT NULL,
  `user_id` int(11) NOT NULL,
  `movie_id` varchar(100) COLLATE utf8_unicode_ci NOT NULL,
  `title` varchar(100) COLLATE utf8_unicode_ci NOT NULL,
  `created` datetime NOT NULL,
  `modified` datetime NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;
```

--
-- Indexes for table `quotes`
--
```
ALTER TABLE `quotes`
  ADD PRIMARY KEY (`id`);
```

--
-- AUTO_INCREMENT for dumped tables
--

--
-- AUTO_INCREMENT for table `quotes`
--
```
ALTER TABLE `quotes`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT;
```