**`quotes`テーブル**

カラム名|型|
|----|---|
|id  | |
|content||
|speaker| |
|movie_id||
|user_id||
|title| |
|created| datetime |
|modified| datetime |

```

SET SQL_MODE = "NO_AUTO_VALUE_ON_ZERO";
SET time_zone = "+00:00";
```

--
-- Database: `movieing_astronaut`
--

-- --------------------------------------------------------

--
-- テーブルの構造 `quotes`
--

```
CREATE TABLE `quotes` (
  `id` int(11) NOT NULL,
  `content` varchar(255) COLLATE utf8_unicode_ci NOT NULL,
  `speaker` varchar(255) COLLATE utf8_unicode_ci NOT NULL,
  `movie_id` varchar(50) COLLATE utf8_unicode_ci NOT NULL,
  `user_id` int(11) NOT NULL,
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