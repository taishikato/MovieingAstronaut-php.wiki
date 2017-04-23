`seen_lists`テーブル

カラム名|型|
|----|---|
|id  | |
|title||
|imdb_id||
|user_id||
|created| datetime |
|modified| datetime |

```
--
-- テーブルの構造 `seen_lists`
--

CREATE TABLE `seen_lists` (
  `id` int(11) NOT NULL,
  `title` varchar(255) COLLATE utf8_unicode_ci NOT NULL,
  `imdb_id` varchar(100) COLLATE utf8_unicode_ci NOT NULL,
  `user_id` int(11) NOT NULL,
  `created` datetime NOT NULL,
  `modified` datetime NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;

--
-- Indexes for dumped tables
--

--
-- Indexes for table `seen_lists`
--
ALTER TABLE `seen_lists`
  ADD PRIMARY KEY (`id`);

--
-- AUTO_INCREMENT for dumped tables
--

--
-- AUTO_INCREMENT for table `seen_lists`
--
ALTER TABLE `seen_lists`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT;
```