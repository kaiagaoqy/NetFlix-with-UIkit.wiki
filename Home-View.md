Home View consists of a `UITableview`, which is embedded with a `UICollectionView` as its table cell
![Views in Home View](https://user-images.githubusercontent.com/112206446/203845105-5a0342a9-b13f-4d35-8900-047b965de797.jpg)

# Table Cell
Here we only look into Table cells, which are the trickiest stuff to deal with in the project

The Table Cells are in fact Collection views scrolled horizontally. The items in the Collection Views have their own customized view showing images and introductions of the movies

So, at the very first we need to keep in mind that we will register two kinds of reusable identifiers for table cells and collection cells.


## Customize sections
A good way to customize sections is to use enumeration and match it with `switch`
1. Define an `enum` with raw values
```swift
enum Sections:Int{
    case TrendingMovies = 0
    case TrendingTv = 1
    case Popular = 2
    case Upcoming = 3
    case TopRated = 4
}
```

in this case, `Sections.Popular.rawValue` will equals to 2

2. Use `switch` and `indexPath.section` to customize sessions
Because here `indexPath.section` returns `Int`, we can match them using `switch` to our predefined enumeration

```swift
func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {
        guard let cell = tableView.dequeueReusableCell(withIdentifier: CollectionViewTableViewCell.identifier, for: indexPath) as? CollectionViewTableViewCell else{
            return UITableViewCell()
        }
        
        switch indexPath.section{
        case Sections.TrendingMovies.rawValue:
            APICaller.shared.getUpcomingMovies{ results in
                switch results{
                case .success(let titles):
                    cell.configure(with: titles)
                case .failure(let error):
                    print(error)
                }
            }
        case Sections.TrendingTv.rawValue:
            APICaller.shared.getTrendingTvs{ results in
                switch results{
                case .success(let titles):
                    cell.configure(with: titles)
                case .failure(let error):
                    print(error)
                }
            }
        case Sections.Upcoming.rawValue:
            APICaller.shared.getUpcomingMovies{ results in
                switch results{
                case .success(let titles):
                    cell.configure(with: titles)
                case .failure(let error):
                    print(error)
                }
            }
        case Sections.Popular.rawValue:
            APICaller.shared.getPopularMovies{ results in
                switch results{
                case .success(let titles):
                    cell.configure(with: titles)
                case .failure(let error):
                    print(error)
                }
            }
        case Sections.TopRated.rawValue:
            APICaller.shared.getTopRatedMovies{ results in
                switch results{
                case .success(let titles):
                    cell.configure(with: titles)
                case .failure(let error):
                    print(error)
                }
            }
        default:
            return UITableViewCell()
            
        }
        return cell
    }
```